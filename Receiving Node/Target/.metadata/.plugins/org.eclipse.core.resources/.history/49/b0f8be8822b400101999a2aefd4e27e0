/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body
  ******************************************************************************
  * @attention
  *
  * Copyright (c) 2025 STMicroelectronics.
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"
#include "spi.h"
#include "gpio.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

#include "LoRa.h"
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <stm32l4xx.h>

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

unsigned char command_basic_1[5]="AT\r\n"; // BASIC
unsigned char command_basic_2[9]="AT+RST\r\n";//BASIC
unsigned char command_ESP_1[14]="AT+CWMODE=1\r\n";//WIFI
unsigned char command_ESP_2[14]="AT+CWQAP\r\n";//WIFI
unsigned char command_ESP_4[25]="AT+CWDHCP=1,1\r\n";//THINGS SPEAK
unsigned char command_ESP_3[50]="AT+CWJAP=\"IOTTEST\",\"pendrive1\"\r\n"; // WIFI ACC-
unsigned char command_ESP_5[49]="AT+CIPSTART=\"TCP\",\"api.thingspeak.com\",80\r\n";
unsigned char command_ESP_6[20]="AT+CIPSEND=64\r\n";
unsigned char command_ESP_7[64]="GET /update?api_key=CRHM7MH4TZ1AOPK1&field1=";
unsigned char command_ESP_8[9]="&field2=";
unsigned char command_ESP_9[9]="\r\n\r\n";
unsigned char command_ESP_10[20]="AT+CIPCLOSE\r\n";
unsigned char Lattitude_string[10];
unsigned char Longitude_string[10];
unsigned char data_string[8];

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/

/* USER CODE BEGIN PV */
	LoRa myLoRa;
	uint8_t LoRa_Status = 0;
	uint8_t RxBuffer[128];
	volatile uint8_t dio0_flag = 0;

/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
/* USER CODE BEGIN PFP */

void Delay_ms(uint32_t ms);
void USART3_Init(void);
void USART3_Write(char data);
char USART3_Read();
void integer_to_ascii(unsigned int Val, unsigned char *str);
void Basic_Commands(void);
void Wifi_Conn_Commands(void);
void Wifi_acc(void);
void Thing_Speak_Command_Start(void);
void Init_ESP8266(void);
void Data_Commands();
void send_coordinates(char *Lattitude, char *Longitude);


/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */

/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_SPI3_Init();
  /* USER CODE BEGIN 2 */

  myLoRa = newLoRa();

  myLoRa.CS_port         = NSS_GPIO_Port;
  myLoRa.CS_pin          = NSS_Pin;
  myLoRa.reset_port      = RST_GPIO_Port;
  myLoRa.reset_pin       = RST_Pin;
  myLoRa.DIO0_port       = DIO0_GPIO_Port;
  myLoRa.DIO0_pin        = DIO0_Pin;
  myLoRa.hSPIx           = &hspi3;

  if(LoRa_init(&myLoRa) == LORA_OK){
  	  LoRa_Status = 1;
//  	  printf("LoRa Okkk...\n");
//  	  fflush(stdout);
  }

  LoRa_startReceiving(&myLoRa);
//  printf("Receiving Start...\n");
//  fflush(stdout);

  char Lattitude[10] = {0};
  char Longitude[10] = {0};

  USART3_Init();
  //ESP8266 INITIALIZTION
  Init_ESP8266();
  //WIFI ACCOUNT & PASSWORD
  Wifi_acc();




  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    /* USER CODE END WHILE */

	  if(dio0_flag){
		  dio0_flag = 0;
		  int len = LoRa_receive(&myLoRa, RxBuffer, sizeof(RxBuffer));
		  if(len > 0){
//			  for(int i = 0; i < len; i++){
//				  printf("%c",RxBuffer[i]);
//				  fflush(stdout);
//			  }
			  memset(Lattitude, 0, sizeof(Lattitude));
			  for(int i = 6, j = 0; i < len && i < 14 && j < (int)(sizeof(Lattitude)-1); i++, j++){
			      Lattitude[j] = (char)RxBuffer[i];
			  }
			      Lattitude[sizeof(Lattitude)-1] = '\0';


			  memset(Longitude, 0, sizeof(Longitude));
			  for(int i = 25, j = 0; i < len && i < 33 && j < (int)(sizeof(Longitude)-1); i++, j++){
			      Longitude[j] = (char)RxBuffer[i];
			  }
			  Longitude[sizeof(Longitude)-1] = '\0';
			  Thing_Speak_Command_Start();
			  Delay_ms(500);
			  send_coordinates(Lattitude, Longitude);
			  Delay_ms(14000);


		  }
		  else{
			  printf("LoRa Received Dummy Data!!!\n");
		  }
	  }

	  //THINGSPEAK COMMAND
	  HAL_Delay(20);

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Configure the main internal regulator output voltage
  */
  if (HAL_PWREx_ControlVoltageScaling(PWR_REGULATOR_VOLTAGE_SCALE1) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_MSI;
  RCC_OscInitStruct.MSIState = RCC_MSI_ON;
  RCC_OscInitStruct.MSICalibrationValue = 0;
  RCC_OscInitStruct.MSIClockRange = RCC_MSIRANGE_6;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_MSI;
  RCC_OscInitStruct.PLL.PLLM = 1;
  RCC_OscInitStruct.PLL.PLLN = 36;
  RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2;
  RCC_OscInitStruct.PLL.PLLQ = RCC_PLLQ_DIV2;
  RCC_OscInitStruct.PLL.PLLR = RCC_PLLR_DIV2;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_3) != HAL_OK)
  {
    Error_Handler();
  }
}

/* USER CODE BEGIN 4 */

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin){

  if(GPIO_Pin == DIO0_Pin){

//	  LoRa_receive(&myLoRa, RxBuffer, 128);
	  dio0_flag = 1;
//	  printf("Interrupt trigger!!\n");
//	  fflush(stdout);

  }
}

void Delay_ms(uint32_t ms)
{
    volatile uint32_t i, j;
    for(i = 0; i < ms; i++)           // outer loop = 1 ms
    {
        for(j = 0; j < 8000; j++)     // inner loop = ~1 ms at 72 MHz
        {
            // just waste cycles
        }
    }
}



void USART3_Init(void){

	RCC->AHB2ENR |= (1 << 2);	//GPIOC
	RCC->APB1ENR1 |= (1 << 18);	//USART3

	//Alternate Function PC4 and PC5 (AF7)
	GPIOC->MODER &= ~(0xF << 8);
	GPIOC->MODER |= (0xA << 8);

	GPIOC->AFR[0] &= ~(0xFF << 16);
	GPIOC->AFR[0] |= (0x77 << 16);

	GPIOC->OSPEEDR &= ~(0xF << 8);
	GPIOC->OSPEEDR |= (0xF << 8);

	//Config USART1
	USART3->CR1 = 0;
	USART3->CR1 |= (0b11 << 2);

	USART3->BRR = 36000000/115200;

	USART3->CR1 |= (1 << 0);

}

void USART3_Write(char data){
	while(!(USART3->ISR & (1 << 7)));
	USART3->TDR = (data & 0xFF);

}

char USART3_Read(){
	while(!(USART3->ISR & (1 << 5)));
	return (char)(USART3->RDR & 0xFF);
}

int __io_putchar(char ch){

	USART3_Write(ch);
	return ch;
}

void integer_to_ascii(unsigned int Val, unsigned char *str)
{
    str[0] = Val/1000 + 0x30;
    Val    = Val%1000;
	str[1] = Val/100 + 0x30;
	Val    = Val%100;
	str[2] = Val/10 + 0x30;
	str[3] = Val%10 + 0x30;
	str[4] = '\0';
}

void Basic_Commands(void)
{
    //"AT\r\n"; // BASIC
	printf("%s",command_basic_1);
	Delay_ms(500);
	//"AT+RST\r\n";//BASIC
	printf("%s",command_basic_2);
	Delay_ms(1000);
}

void Wifi_Conn_Commands(void)
{
	//"AT+CWMODE=1\r\n";//WIFI
	printf("%s",command_ESP_1);
	Delay_ms(500);
	//"AT+CWQAP\r\n";//WIFI
	printf("%s",command_ESP_2);
	Delay_ms(500);

}

void Wifi_acc(void)
{
   //"AT+CWJAP=; // WIFI ACC;
   printf("%s",command_ESP_3);
   Delay_ms(8000);
}

void Thing_Speak_Command_Start(void)
{
	//"AT+CWDHCP=1,1\r\n";//THINGS SPEAK
	printf("%s",command_ESP_4);
	Delay_ms(5000);
}

void Data_Commands()
{
	//"AT+CIPSTART=\"TCP\",\"184.106.153.149\",80\r\n";
	printf("%s",command_ESP_5);
	Delay_ms(5000);
	//"AT+CIPSEND=64\r\n";
	printf("%s",command_ESP_6);
    Delay_ms(5000);
    //"GET /update?api_key=J4467UDKM1YL0EXH&field1=";
	printf("%s",command_ESP_7);

	printf("%s",data_string);
	//"\r\n\r\n";
	printf("%s",command_ESP_9);
	Delay_ms(1000);
	//"AT+CIPCLOSE\r\n"
	printf("%s",command_ESP_10);
	Delay_ms(5000);
}
void send_coordinates(char *Lattitude, char *Longitude){

	char http_request[256];
	char cipsend_cmd[32];
	int req_len, cipsend_len;

	if (Lattitude == NULL) Lattitude = "";

	if (Longitude == NULL) Longitude = "";
	//"AT+CIPSTART=\"TCP\",\"184.106.153.149\",80\r\n";
	printf("%s",command_ESP_5);
	Delay_ms(5000);

	req_len = snprintf(http_request, sizeof(http_request),
	                       "GET /update?api_key=CRHM7MH4TZ1AOPK1&field1=%s&field2=%s\r\n\r\n",
	                       Lattitude, Longitude);

	if (req_len < 0) {
//	        printf("HTTP snprintf error\n");
//	        fflush(stdout);
	        return;
	    }
	    if (req_len >= (int)sizeof(http_request)) {
//	        printf("HTTP request truncated (coords too long)\n");
//	        fflush(stdout);
	        return;
	    }

	    cipsend_len = snprintf(cipsend_cmd, sizeof(cipsend_cmd), "AT+CIPSEND=%d\r\n", req_len);
	        if (cipsend_len < 0 || cipsend_len >= (int)sizeof(cipsend_cmd)) {
//	            printf("CIPSEND snprintf error\n");
//	            fflush(stdout);
	            return;
	        }
	        printf("%s", cipsend_cmd);
	            fflush(stdout);


	            Delay_ms(2000);


	            printf("%s", http_request);
	            fflush(stdout);


	            Delay_ms(3000);


	            printf("%s", command_ESP_10);   // AT+CIPCLOSE
	            fflush(stdout);
	            Delay_ms(3000);
}


void Init_ESP8266(void)
{
	Delay_ms(5000);
	Basic_Commands();
	Wifi_Conn_Commands();
}

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}

#ifdef  USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */
