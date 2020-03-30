# STM32

[TOC]

## STM32H7

### 使用STM32Cube初始化lwip的細節

#### 沒有FreeRTOS

我用

STM32CubeIDE Version: 1.2.1

STM32Cube FW_H7 V1.6.0

測試20191015的iSC

![image-20200207103256174](pic/STM32/image-20200207103256174.png)



![image-20200207103531942](pic/STM32/image-20200207103531942.png)

MPU啟動起來

![image-20200207111959777](pic/STM32/image-20200207111959777.png)

---

<project>/STM32H743IITX_FLASH.ld 要定義lwip_sec，位置與MPU中定義的位置對應。 

```powershell
  .lwip_sec (NOLOAD) : {
    . = ABSOLUTE(0x30040000);
    *(.RxDecripSection) 
    
    . = ABSOLUTE(0x30040060);
    *(.TxDecripSection)
    
    . = ABSOLUTE(0x30040200);
    *(.RxArraySection) 
  } >RAM_D2 AT> FLASH
```

不然<project>/LWIP/Target/ethernetif.c中的

`.RxDecripSection`

`.TxDecripSection`

`.RxArraySection`

不知道會索引到哪裡去

```c++
#elif defined ( __GNUC__ ) /* GNU Compiler */ 

ETH_DMADescTypeDef DMARxDscrTab[ETH_RX_DESC_CNT] __attribute__((section(".RxDecripSection"))); /* Ethernet Rx DMA Descriptors */
ETH_DMADescTypeDef DMATxDscrTab[ETH_TX_DESC_CNT] __attribute__((section(".TxDecripSection")));   /* Ethernet Tx DMA Descriptors */
uint8_t Rx_Buff[ETH_RX_DESC_CNT][ETH_RX_BUFFER_SIZE] __attribute__((section(".RxArraySection"))); /* Ethernet Receive Buffers */

#endif
```

---

<project>/LWIP/App/lwip.c 不知道為什麼不會產生 IP Address的設定 要自己補上USER CODE BEGIN 3的部分

``` c++
void MX_LWIP_Init(void)
{
  /* IP addresses initialization */
  /* Initilialize the LwIP stack without RTOS */
  lwip_init();

  /* IP addresses initialization without DHCP (IPv4) */
  IP4_ADDR(&ipaddr, IP_ADDRESS[0], IP_ADDRESS[1], IP_ADDRESS[2], IP_ADDRESS[3]);
  IP4_ADDR(&netmask, NETMASK_ADDRESS[0], NETMASK_ADDRESS[1] , NETMASK_ADDRESS[2], NETMASK_ADDRESS[3]);
  IP4_ADDR(&gw, GATEWAY_ADDRESS[0], GATEWAY_ADDRESS[1], GATEWAY_ADDRESS[2], GATEWAY_ADDRESS[3]);

  /* add the network interface (IPv4/IPv6) without RTOS */
  netif_add(&gnetif, &ipaddr, &netmask, &gw, NULL, &ethernetif_init, &ethernet_input);

  /* Registers the default network interface */
  netif_set_default(&gnetif);

  if (netif_is_link_up(&gnetif))
  {
    /* When the netif is fully configured this function must be called */
    netif_set_up(&gnetif);
  }
  else
  {
    /* When the netif link is down this function must be called */
    netif_set_down(&gnetif);
  }

/* USER CODE BEGIN 3 */

  uint8_t IP_ADDRESS[4] = {192, 168, 1, 1};
  uint8_t NETMASK_ADDRESS[4] = {255, 255, 255, 0};
  uint8_t GATEWAY_ADDRESS[4] = {0, 0, 0, 0};
  ip_addr_t ipaddr;
  ip_addr_t netmask;
  ip_addr_t gw;
  IP4_ADDR(&ipaddr, IP_ADDRESS[0], IP_ADDRESS[1], IP_ADDRESS[2], IP_ADDRESS[3]);
  IP4_ADDR(&netmask, NETMASK_ADDRESS[0], NETMASK_ADDRESS[1] , NETMASK_ADDRESS[2], NETMASK_ADDRESS[3]);
  IP4_ADDR(&gw, GATEWAY_ADDRESS[0], GATEWAY_ADDRESS[1], GATEWAY_ADDRESS[2], GATEWAY_ADDRESS[3]);

  /* change network address */
  netif_set_addr(&gnetif, &ipaddr, &netmask, &gw);

/* USER CODE END 3 */
}
```

---

<project>/Core/Src/main.c

必須在初始化的階段執行一次快取的清理

```c++
  /* USER CODE BEGIN 2 */
  SCB_CleanInvalidateDCache();
  /* USER CODE END 2 */
```

記得在主迴圈補上LWIP的處理函數

```c++
  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
	  MX_LWIP_Process();
  }
  /* USER CODE END 3 */
```

這樣就可以讓電腦 ping 192.168.1.1 可以運作

版本庫紀錄https://bitbucket.org/HowardCheng/lwip_init_note/src/none_FreeRTOS/

---

#### 有FreeRTOS

![image-20200207115828982](pic/STM32/image-20200207115828982.png)

啟動之後

就不用補上MX_LWIP_Process()

但在產生程式碼前記得要手動將Ethernet global的中斷打開

![image-20200207114908164](pic/STM32/image-20200207114908164.png)

---

FreeRTOS啟動後產生出來的<project>/LWIP/App/lwip.c有包含IP設定的初始化，USER CODE BEGIN 3的部分就不需要再增加程式了

版本庫紀錄https://bitbucket.org/HowardCheng/lwip_init_note/src/FreeRTOS/

## makefile

https://www.cnblogs.com/RegressionWorldLine/p/11900740.html

# [Home](./Home)