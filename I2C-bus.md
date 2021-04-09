## Эксперименты с I2C на Hi3518EV200
### Настройка i2c-x через device tree
В стандартном драйвере i2c-hisilicon отсутствует включение пинов в режим i2c если они проставлены в dts. Чтобы драйвер автоматически выставлял нужные пины в режим i2c достаточно добавить следующий код в начало `hi_i2c_hw_init` (linux/drivers/i2c/busses/i2c-hisilicon.c)
```
#ifdef CONFIG_ARCH_HI3518EV200 // Возможно аналогично для похожих чипов
if(pinfo->mem->start = 0x200d0000 /* адрес i2c-0 */) {
    writel(0x2, 0x200f0040);
    writel(0x2, 0x200f0044);
}
if(pinfo->mem->start = 0x20240000 /* адрес i2c-1 */) {
    writel(0x1, 0x200f0050);
    writel(0x1, 0x200f0054);
}
if(pinfo->mem->start = 0x20250000 /* адрес i2c-2 */) {
    writel(0x1, 0x200f0060);
    writel(0x1, 0x200f0064);
}
#endif
```