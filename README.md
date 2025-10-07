# Interface a digital output for the ARM development board and blink the led 5 times with a delay of 500 ms.
# NAME:KARTHIK G.
# REG NO:212223220043
## Create a New Project

Open STM32CubeIDE → File > New > STM32 Project

Select your board/MCU (e.g., NUCLEO-F401RE or STM32F103C8T6)

Name your project → Click Finish

## Configure GPIO in CubeMX

In the Pinout & Configuration tab:

Select pin PA5 (or the pin where your LED is connected)

Set it as GPIO_Output

## Generate Code

Click Project > Generate Code

STM32CubeIDE will generate startup code and peripheral drivers

## Modify main.c

Open Core/Src/main.c and replace the main loop code with the following snippet inside /* USER CODE BEGIN 2 */:

for (int i = 0; i < 5; i++)
{
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);   // LED ON
    HAL_Delay(500);                                       // 500 ms
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET); // LED OFF
    HAL_Delay(500);                                       // 500 ms
}

## Build and Upload

Connect the board via USB

Click Build (hammer icon)

Click Run/Debug (green play button) to flash the program
## CODE
```
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);

int main(void)
{
  /* MCU Configuration--------------------------------------------------------*/
  HAL_Init();                // Initialize the HAL library
  SystemClock_Config();      // Configure the system clock
  MX_GPIO_Init();            // Initialize all configured peripherals (GPIO)

  /* USER CODE BEGIN 2 */
  for (int i = 0; i < 5; i++)   // Blink LED 5 times
  {
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);   // LED ON
    HAL_Delay(500);                                       // 500 ms delay

    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET); // LED OFF
    HAL_Delay(500);                                       // 500 ms delay
  }
  /* USER CODE END 2 */

  while (1)
  {
    // Infinite loop (after 5 blinks LED stays OFF)
  }
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Configure the main internal regulator output voltage */
  __HAL_RCC_PWR_CLK_ENABLE();
  __HAL_PWR_VOLTAGESCALING_CONFIG(PWR_REGULATOR_VOLTAGE_SCALE2);

  /** Initializes the RCC Oscillators */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSI;
  RCC_OscInitStruct.PLL.PLLM = 16;
  RCC_OscInitStruct.PLL.PLLN = 336;
  RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV4;
  RCC_OscInitStruct.PLL.PLLQ = 7;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOA_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);

  /*Configure GPIO pin : PA5 */
  GPIO_InitStruct.Pin = GPIO_PIN_5;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
}

/**
  * @brief Error Handler
  * @retval None
  */
void Error_Handler(void)
{
  while(1)
  {
    // Stay here if error
  }
}
```
## OUTPUT

## OFF
<img width="1197" height="815" alt="Screenshot 2025-10-07 085708" src="https://github.com/user-attachments/assets/4724ad02-d1dd-4ae6-bba0-4b4c6e3e4f71" />

## ON
<img width="1195" height="810" alt="Screenshot 2025-10-07 085701" src="https://github.com/user-attachments/assets/8e22a81f-59c3-4813-a8fb-0eb5de5d4b3d" />


## 6. Result

The LED connected to PA5 will blink 5 times with 500 ms ON/OFF intervals

After 5 blinks, the LED will stay OFF
