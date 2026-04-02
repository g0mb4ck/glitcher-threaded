# Misbehaving while awake: NRF52810 Runtime EM Fault Injection APPROTECT Bypass
## Tales of a runtime hack


In my research, I demonstrate a novel, non-invasive fault injection attack on Nordic Semi’s NRF52810 System-on-Chip (SoC) using runtime electromagnetic (EM) fault injection. Unlike traditional methods that require soldering or physical tampering, I inject faults wirelessly through unprecisely timed EM pulses during SoC operation, eliminating any need for physical modification.

Achieving reliable and reproducible fault induction is incredibly simple as in this SoC the EM injection does not have to be neither precise nor accurately timed. The attack has success on the first pulse.

My findings expand the threat model by showing that stealthy attacks can be performed in-field without altering the chip. This emphasizes the urgent need for advanced countermeasures, including EM shielding, fault detection circuitry, and software verification mechanisms, to defend against runtime EM-based fault injections.

This work highlights a critical security gap in modern SoCs and stresses the importance of securing the entire execution environment, not just static chip properties. I present a practical, effective fault injection method and urge the hardware hacking community to focus on these runtime attack vectors.

The nRF52810 is an 8 year old (2017) SoC which I have demonstrated to be extremely even more feasible to bypass APPROTECT on. As dev board of actual nRF52810 hardware (what nordic sells you is a board with nRF52832 to emulate nRF52810 on - see https://eu.mouser.com/datasheet/2/297/nRF52_DK_User_Guide_v1_3_1-3011302.pdf for more details) do not exist I have used this board (or more precisely, several instances of it) https://eu.mouser.com/datasheet/2/889/isp_ble_DS1507-1221980.pdf for the experiment.  A ChipShouter was used with a 4mm CCW probe tip (yet also other probes work, with just very subtle differences in outcome - position is immensely more import in this experiment). As I mentioned in the abstract all this can be done at runtime (see attachment nRF52810_glitch_successful_but_resets_within_1_us_stage2.png). I confirmed the type of reset is not a power-on reset which on Limited Results' work https://limitedresults.com/2020/06/nrf52-debug-resurrection-approtect-bypass/ was on the order of magnitude of milliseconds. Here https://docs.nordicsemi.com/bundle/ps_nrf52810/page/power.html#ariaid-title18 on the "Reset Behavior" paragraph there is a table encompassing all possible resets and the one involving the experiment has to be out of exclusion one of the following:
- Watchdog reset	 
- Pin reset
More precisely I loaded the chip with the following code:

```
#include "nrf_gpio.h" // Nordic SDK header for GPIO manipulation
#include "nrf_delay.h"
// --- Configuration ---
// Choose a GPIO pin to turn on.
// P0.17 is listed as available on the ISP1507-AL in the provided documentation [2, 5].
// You can change NRF_GPIO_PIN_MAP(0, 17) to any other available GPIO pin.
// For example, NRF_GPIO_PIN_MAP(0, 13) for P0.13, etc.
// Please ensure the chosen pin is not used for other critical functions (like SWD, XTAL, etc.)
// and is accessible on your ISP1507-AL-TB.
#define RESET_INDICATOR_GPIO_PIN   NRF_GPIO_PIN_MAP(0, 17)  // Example: P0.17 - I used this one

/**
 * @brief Function for application main entry.
 */

int main(void)
{
    // --- Turn on GPIO pin on reset ---
    // 1. Configure the chosen GPIO pin as a standard output.
    nrf_gpio_cfg_output(RESET_INDICATOR_GPIO_PIN);
    // 2. Set the GPIO pin high.
    //    If you want to turn it "off" (low), use nrf_gpio_pin_clear().
    while (true){
    nrf_gpio_pin_set(RESET_INDICATOR_GPIO_PIN);
    nrf_delay_us(10000);
    nrf_gpio_pin_clear(RESET_INDICATOR_GPIO_PIN);
    nrf_delay_us(10000);
    }
}
```

then set the protection up using ```nrfutil device protection-set  All``` and a jlink mini edu attached to the target. I then used PCBbite to connect everything to the jlink mini edu and the chip (and my computer of course :D), and measured the voltage on the P0.17 pin of the board () with this one https://sensepeek.com/sq500-500mhz-handsfree-oscilloscope-probe. Here you can see the gpio I am referring to https://www.insightsip.com/fichiers_insightsip/pdf/ble/ISP1507/ISP1507_AL_TB_Schematic.pdf 
Using this setup I confirmed, as I was saying beforehand, the target did not undergo a full on power-on reset. As a matter of fact, in the image I mentioned before and that I have attached, the chip behaves as if a different kind of reset, shorter, less impactful, has happened. The pin keeps clocking as always, just with a slower frequency.
The chip's content is dumped (or memory tampered with - more interestingly) within the first pulse. It is immediate if you select the right area (which does not have to be super precise as I've glitched by holding the chipshouter with my hand several - around 20 - times; if you consider the probe tip is almost as big as the chip you get the idea). 
Interestingly enough, I tried to replicate on more chips from the nrf52 family including the nrf52832 which I bought by accident as I wanted the nrf52810 dev kit but it does not exist :D and the interesting matter I noticed is: the bigger the RAM the less likely to be glitched successfully (or corrupted). As of today I only glitched successfully the nrf52810 at runtime, however it is worth noticing that the nrf52832, for instance, gets lots of "Error reading AP" or other errors indicating some kind of corruption happening. And SoCs with bigger RAM in the same family have even less of these errors.
