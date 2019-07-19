### How to soft reset Arduino 101

Here is the function to soft reset a 101. RedHunter provided the code.
__HAVE NOT BEEN TESTED YET !__

```C
#define SCSS_RSTC 0x570
#define RSTC_WARM_RESET (1 << 1)
void reboot(void)
{
  SCSS_REG_VAL(SCSS_SS_CFG) |= ARC_HALT_REQ_A;
  SCSS_REG_VAL(SCSS_RSTC) = RSTC_WARM_RESET;
}

```
