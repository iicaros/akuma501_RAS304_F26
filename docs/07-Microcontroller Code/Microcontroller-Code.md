---
title: Microcontroller Code
---

## Overview

This code runs on the PIC18F57Q43 Curiosity Nano for Board 5 of Team 104's smart gripper, the slip detection subsystem. It was written in MPLAB X with MCC Melody generating the I2C1 and UART drivers. The microcontroller reads the SparkFun LIS3DH accelerometer over I2C (SCL on RB1, SDA on RB2) at 100 Hz in high-resolution ±2 g mode, giving 1 mg per count. Each sample is streamed to the PC over the Curiosity Nano's USB serial port (UART5, 115200 baud) as a CSV line of `x_mg,y_mg,z_mg,level_mg,shaking`, so a board resting flat reads roughly 0, 0, +1000.

Shake (slip) detection uses a fixed-point low-pass filter to track gravity on each axis. The filtered gravity is subtracted from each sample, and the absolute differences are summed into a movement level in mg. When the level goes above 1000 mg the board is marked as shaking, and it stays in that state until 0.5 s after the last shake. While shaking, the board sends `shake detected, level=<mg>` to the main hub (Board 1) on UART3 TX (RA2, J2 pin 2) as soon as shaking starts and then every 250 ms with the highest level seen. This message is sent without blocking, so the accelerometer loop never waits on the UART.

The E-STOP input comes in on RB0 (J2 pin 3) and is active low. The internal weak pull-up is on, so the board runs normally when nothing is connected. When E-STOP is pulled low (debounced over two reads), the accelerometer is powered down, streaming and shake detection stop, and the red LED blinks at 2 Hz. When E-STOP is released, the accelerometer is set up again and normal operation resumes.

| LED | State | Meaning |
|---|---|---|
| D3 Green (RD0) | On | Accelerometer found and running |
| D4 Red (RD1) | Blinking | Accelerometer not found |
| D4 Red (RD1) | On | Shaking detected |
| D4 Red (RD1) | Fast 2 Hz blink, others off | E-STOP active |
| Nano LED0 (RF3) | Blinking | Main loop running |

## Code

```c
/*
 * Team 104 - Slip Subsystem
 * Step 2: Stream LIS3DH accelerometer data over the Curiosity Nano's USB serial port
 *
 * Hardware (AK_SubSystemSchematic Rev D):
 *   D3 Green -> RD0, active high
 *   D4 Red   -> RD1, active high
 *   LED0     -> RF3 (on the Nano), active low
 *   LIS3DH   -> I2C1: SCL = RB1, SDA = RB2
 *   USB CDC  -> UART5: TX = RF0, RX = RF1 (Nano's virtual COM port)
 *
 * MCC Melody needs:
 *   - I2C1 Host, 100 kHz, interrupt driven, SCL RB1 / SDA RB2
 *   - UART5, 115200 8N1, "Redirect Printf to UART" enabled, TX RF0 / RX RF1
 *   - UART3, 115200 8N1, TX RA2 (team link to host board)
 *   - UART1, 115200 8N1, RX RC4 (team link from host board)
 *
 * Output: CSV lines "x_mg,y_mg,z_mg,level_mg,shaking" at 100 Hz.
 * Flat on a table you should see roughly 0, 0, +1000.
 *
 * LEDs:
 *   D3 green  on       = accelerometer found and running
 *   D4 red    blinking = accelerometer not found
 *   D4 red    on       = shaking detected
 *   Nano LED0 blinking = main loop alive
 *   D4 red    fast 2 Hz blink, everything else off
 *                      = E-STOP active (resumes when ESTOP goes high)
 *
 * E-STOP: RB0 (J2 pin 3), active low.
 * Team link: UART3 TX on RA2 (J2 pin 2), 115200 baud - "shake detected, level=<mg>"
 *            UART1 RX on RC4 (J2 pin 1), 115200 baud
 */

#include "mcc_generated_files/system/system.h"
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <stdlib.h>

/* Send printf output to UART5 (USB serial to the PC) */
void putch(char c)
{
    while (!UART5_IsTxReady()) { }
    UART5_Write((uint8_t)c);
}

/* ======================= LEDs ======================= */
#define LED_GREEN_LAT   LATDbits.LATD0
#define LED_RED_LAT     LATDbits.LATD1
#define LED_NANO_LAT    LATFbits.LATF3

typedef enum { LED_GREEN, LED_RED, LED_NANO } led_t;

static void LED_Init(void)
{
    ANSELDbits.ANSELD0 = 0;
    ANSELDbits.ANSELD1 = 0;
    ANSELFbits.ANSELF3 = 0;

    LED_GREEN_LAT = 0;
    LED_RED_LAT   = 0;
    LED_NANO_LAT  = 1;      // active low -> off

    TRISDbits.TRISD0 = 0;
    TRISDbits.TRISD1 = 0;
    TRISFbits.TRISF3 = 0;
}

static void LED_Set(led_t led, bool on)
{
    switch (led) {
        case LED_GREEN: LED_GREEN_LAT = on ? 1 : 0; break;
        case LED_RED:   LED_RED_LAT   = on ? 1 : 0; break;
        case LED_NANO:  LED_NANO_LAT  = on ? 0 : 1; break;
    }
}

static void LED_Toggle(led_t led)
{
    switch (led) {
        case LED_GREEN: LED_GREEN_LAT ^= 1; break;
        case LED_RED:   LED_RED_LAT   ^= 1; break;
        case LED_NANO:  LED_NANO_LAT  ^= 1; break;
    }
}

/* ======================= LIS3DH ======================= */
#define LIS3DH_ADDR_SA0_LOW     0x18
#define LIS3DH_ADDR_SA0_HIGH    0x19

#define LIS3DH_WHO_AM_I         0x0F
#define LIS3DH_WHO_AM_I_VALUE   0x33
#define LIS3DH_CTRL_REG1        0x20
#define LIS3DH_CTRL_REG4        0x23
#define LIS3DH_STATUS_REG       0x27
#define LIS3DH_OUT_X_L          0x28
#define LIS3DH_AUTO_INCREMENT   0x80    // set MSB of register address for multi-byte reads

#define LIS3DH_STATUS_ZYXDA     0x08    // new X/Y/Z data available

static uint8_t lis3dh_addr = LIS3DH_ADDR_SA0_HIGH;

/* Wait for the (non-blocking) MCC I2C transfer to finish. Returns true on success. */
static bool I2C_WaitDone(void)
{
    uint32_t timeout = 200000UL;
    while (I2C1_IsBusy()) {
        if (--timeout == 0) return false;
    }
    return I2C1_ErrorGet() == I2C_ERROR_NONE;
}

static bool LIS3DH_WriteReg(uint8_t reg, uint8_t value)
{
    uint8_t buf[2] = { reg, value };
    if (!I2C1_Write(lis3dh_addr, buf, 2)) return false;
    return I2C_WaitDone();
}

static bool LIS3DH_ReadRegs(uint8_t reg, uint8_t *data, uint8_t len)
{
    uint8_t sub = (len > 1) ? (uint8_t)(reg | LIS3DH_AUTO_INCREMENT) : reg;
    if (!I2C1_WriteRead(lis3dh_addr, &sub, 1, data, len)) return false;
    return I2C_WaitDone();
}

static bool LIS3DH_Probe(uint8_t addr)
{
    uint8_t id = 0;
    lis3dh_addr = addr;
    if (!LIS3DH_ReadRegs(LIS3DH_WHO_AM_I, &id, 1)) return false;
    return id == LIS3DH_WHO_AM_I_VALUE;
}

static bool LIS3DH_Init(void)
{
    if (!LIS3DH_Probe(LIS3DH_ADDR_SA0_HIGH) && !LIS3DH_Probe(LIS3DH_ADDR_SA0_LOW)) {
        return false;
    }

    /* CTRL_REG1: ODR = 100 Hz (0101), normal mode, X/Y/Z enabled */
    if (!LIS3DH_WriteReg(LIS3DH_CTRL_REG1, 0x57)) return false;

    /* CTRL_REG4: BDU = 1 (no torn reads), FS = +/-2 g, HR = 1 (12-bit, 1 mg/digit) */
    if (!LIS3DH_WriteReg(LIS3DH_CTRL_REG4, 0x88)) return false;

    return true;
}

static void LIS3DH_PowerDown(void)
{
    (void)LIS3DH_WriteReg(LIS3DH_CTRL_REG1, 0x00);   // ODR = 0 -> power-down mode
}

/* Reads one X/Y/Z sample in milli-g. Returns false if no new data or a bus error. */
static bool LIS3DH_ReadXYZ_mg(int16_t *x, int16_t *y, int16_t *z)
{
    uint8_t status = 0;
    uint8_t raw[6];

    if (!LIS3DH_ReadRegs(LIS3DH_STATUS_REG, &status, 1)) return false;
    if (!(status & LIS3DH_STATUS_ZYXDA)) return false;

    if (!LIS3DH_ReadRegs(LIS3DH_OUT_X_L, raw, 6)) return false;

    /* 12-bit left-justified two's complement; in HR +/-2 g mode 1 LSB = 1 mg */
    *x = (int16_t)((uint16_t)raw[1] << 8 | raw[0]) >> 4;
    *y = (int16_t)((uint16_t)raw[3] << 8 | raw[2]) >> 4;
    *z = (int16_t)((uint16_t)raw[5] << 8 | raw[4]) >> 4;
    return true;
}

/* ======================= E-STOP =======================
 * ESTOP comes in on RB0 (nano pin 46) from J2 pin 3. Active LOW.
 *
 * Not latched - follows the signal:
 *   ESTOP low  -> stop all operation: accelerometer powered down, streaming
 *                 and shake detection stopped, green/Nano LEDs off,
 *                 red LED (D4) blinks at 2 Hz
 *   ESTOP high -> accelerometer re-initialised and normal operation resumes
 * Both edges need 2 matching reads in a row so noise doesn't toggle it.
 *
 * RB0's internal weak pull-up is on, so if nothing is connected the input
 * reads HIGH and the board runs normally. The host board pulls ESTOP LOW
 * to stop it. Bench test: jumper J2 pin 3 to GND (J2 pin 8) = E-STOP.
 */
#define ESTOP_ACTIVE()      (PORTBbits.RB0 == 0)   // active LOW (matches host board)
#define ESTOP_DEBOUNCE      2       // reads in a row before the state changes
#define ESTOP_BLINK_LOOPS   250     // ~250 ms per toggle -> 2 Hz blink

static void ESTOP_Init(void)
{
    ANSELBbits.ANSELB0 = 0;   // digital
    TRISBbits.TRISB0   = 1;   // input
    INLVLBbits.INLVLB0 = 0;   // TTL levels: a 3.3 V high still counts as high when the PIC runs at 5 V
    WPUBbits.WPUB0     = 1;   // internal weak pull-up: unconnected = run
}

/* Debounced E-STOP state. Call once per main-loop pass. */
static bool ESTOP_Update(bool current)
{
    static uint8_t count = 0;
    if (ESTOP_ACTIVE() != current) {
        if (++count >= ESTOP_DEBOUNCE) {
            count = 0;
            return !current;
        }
    } else {
        count = 0;
    }
    return current;
}

/* ======================= Shake detection ======================= */
#define SHAKE_THRESHOLD_MG    1000     // raise if it triggers on bumps, lower if shakes are missed
#define SHAKE_HOLD_SAMPLES    50      // 50 samples @ 100 Hz = 0.5 s after the last shake

static int32_t grav_x8, grav_y8, grav_z8;   // gravity estimate x8 (fixed point)
static uint8_t calm_count = SHAKE_HOLD_SAMPLES;

static void Shake_Init(int16_t x, int16_t y, int16_t z)
{
    grav_x8 = (int32_t)x * 8;
    grav_y8 = (int32_t)y * 8;
    grav_z8 = (int32_t)z * 8;
}

/* Returns the movement level in mg and updates *shaking */
static uint16_t Shake_Update(int16_t x, int16_t y, int16_t z, bool *shaking)
{
    /* Low-pass: gravity += (sample - gravity) / 8 */
    grav_x8 += x - grav_x8 / 8;
    grav_y8 += y - grav_y8 / 8;
    grav_z8 += z - grav_z8 / 8;

    int16_t dx = x - (int16_t)(grav_x8 / 8);
    int16_t dy = y - (int16_t)(grav_y8 / 8);
    int16_t dz = z - (int16_t)(grav_z8 / 8);

    uint16_t level = (uint16_t)(abs(dx) + abs(dy) + abs(dz));

    if (level > SHAKE_THRESHOLD_MG) {
        calm_count = 0;
    } else if (calm_count < SHAKE_HOLD_SAMPLES) {
        calm_count++;
    }
    *shaking = (calm_count < SHAKE_HOLD_SAMPLES);
    return level;
}

/* ======================= Team link (UART3 TX -> host board) =======================
 * UART3, 115200 baud, TX on RA2 -> J2 pin 2 (UART_TX).
 *
 * While the board is shaking it sends:
 *     shake detected, level=<mg>\r\n
 * - once as soon as shaking starts
 * - then every TEAM_REPORT_SAMPLES while it keeps shaking, with the
 *   highest level seen since the last message
 *
 * At 115200 baud one message takes ~2-3 ms to send. It is rate limited so the
 * host board isn't flooded with a message on every 100 Hz sample. Sending is
 * non-blocking: Team_Service() pushes out a byte whenever UART3 has room, so
 * the accelerometer loop never waits on it.
 */
#define TEAM_REPORT_SAMPLES   25      // 25 samples @ 100 Hz = a message every 250 ms while shaking

static char    team_buf[40];
static uint8_t team_len = 0;
static uint8_t team_idx = 0;

static bool Team_Busy(void)
{
    return team_idx < team_len;
}

/* Queue a message. Returns false if the previous one is still going out. */
static bool Team_SendShake(uint16_t level)
{
    if (Team_Busy()) return false;
    team_len = (uint8_t)sprintf(team_buf, "shake detected, level=%u\r\n", level);
    team_idx = 0;
    return true;
}

/* Call every loop pass - sends whatever UART3 can take right now */
static void Team_Service(void)
{
    while (Team_Busy() && UART3_IsTxReady()) {
        UART3_Write((uint8_t)team_buf[team_idx++]);
    }
}

static void Team_Cancel(void)
{
    team_len = 0;
    team_idx = 0;
}

/* ======================= main ======================= */

/* Bring the accelerometer up (retrying until it answers) and seed the shake filter.
   Returns false if E-STOP goes active while waiting. */
static bool Accel_Start(void)
{
    int16_t x, y, z;

    while (!LIS3DH_Init()) {
        printf("LIS3DH not found (tried 0x18 and 0x19) - check 3v3 rail and I2C wiring\r\n");
        LED_Toggle(LED_RED);
        for (uint16_t i = 0; i < 1000; i++) {      // 1 s, but keep watching E-STOP
            if (ESTOP_ACTIVE()) return false;
            __delay_ms(1);
        }
    }
    LED_Set(LED_RED, false);
    LED_Set(LED_GREEN, true);            // green = accelerometer found and running
    printf("LIS3DH found at 0x%02X\r\n", lis3dh_addr);

    /* Seed the gravity filter with a real sample so it doesn't start at 0 */
    while (!LIS3DH_ReadXYZ_mg(&x, &y, &z)) { }
    Shake_Init(x, y, z);
    calm_count = SHAKE_HOLD_SAMPLES;     // start "not shaking"

    printf("x_mg,y_mg,z_mg,level_mg,shaking\r\n");
    return true;
}

static void Operation_Stop(void)
{
    printf("\r\n*** E-STOP active: operation stopped ***\r\n");
    Team_Cancel();                       // drop any half-sent team message
    LIS3DH_PowerDown();
    LED_Set(LED_GREEN, false);
    LED_Set(LED_NANO,  false);
    LED_Set(LED_RED,   true);            // start of the blink
}

int main(void)
{
    SYSTEM_Initialize();
    INTERRUPT_GlobalInterruptEnable();   // MCC I2C driver is interrupt driven
    LED_Init();
    ESTOP_Init();

    __delay_ms(10);                      // LIS3DH boot time
    printf("\r\nRAS304 slip subsystem - LIS3DH stream\r\n");

    bool     estop     = ESTOP_ACTIVE(); // start in whatever state the pin is in
    bool     running   = false;          // accelerometer up and streaming
    bool     shaking   = false;
    uint8_t  heartbeat = 0;
    uint16_t blink     = 0;
    bool     was_shaking  = false;
    uint16_t shake_peak   = 0;       // highest level since the last team message
    uint8_t  report_count = 0;

    if (estop) Operation_Stop();

    while (1)
    {
        bool new_estop = ESTOP_Update(estop);

        /* ---- state changes ---- */
        if (new_estop && !estop) {
            Operation_Stop();
            running = false;
            blink = 0;
        } else if (!new_estop && estop) {
            printf("\r\n*** E-STOP released: resuming ***\r\n");
            LED_Set(LED_RED, false);
        }
        estop = new_estop;

        /* ---- E-STOP active: just blink red ---- */
        if (estop) {
            if (++blink >= ESTOP_BLINK_LOOPS) {
                blink = 0;
                LED_Toggle(LED_RED);
                if (LED_RED_LAT) {       // every other toggle = twice a second
                    printf("E-STOP active, RB0 reads %d (needs 1 to run)\r\n", PORTBbits.RB0);
                }
            }
            __delay_ms(1);
            continue;
        }

        /* ---- normal operation ---- */
        Team_Service();                  // keep the team message going out

        if (!running) {
            was_shaking = false;
            running = Accel_Start();     // false if E-STOP hit while waiting
            continue;
        }

        int16_t x, y, z;
        if (LIS3DH_ReadXYZ_mg(&x, &y, &z)) {
            uint16_t level = Shake_Update(x, y, z, &shaking);

            LED_Set(LED_RED, shaking);   // D4 on while shaking

            /* Tell the host board while shaking */
            if (shaking) {
                if (level > shake_peak) shake_peak = level;

                bool due = !was_shaking || (++report_count >= TEAM_REPORT_SAMPLES);
                if (due && Team_SendShake(shake_peak)) {
                    shake_peak   = 0;
                    report_count = 0;
                }
            } else {
                shake_peak   = 0;
                report_count = 0;
            }
            was_shaking = shaking;

            printf("%d,%d,%d,%u,%d\r\n", x, y, z, level, shaking ? 1 : 0);

            if (++heartbeat >= 10) {     // Nano LED blinks ~5 Hz while running
                heartbeat = 0;
                LED_Toggle(LED_NANO);
            }
        }
        __delay_ms(1);
    }
}
```

## Resources

The main.c source file is available [*here*](main.c), and the Zip folder of the MPLAB X project [*here*](RAS304-Slip-Subsystem.X.zip)
