Some STM32 series have a built in Random Number Generator (RNG). The following is a short guide on how to get it setup. 

The information on this page, especially the class implementation, is pulled from [this tutorial ](https://www.youtube.com/watch?v=v3waRSyUiYs&list=PLZG3B16V95OAL5ia8RCtLvGbGFwFicVoL&index=7&t=827s) 

Firstly, activate it in CubeMX. Security → RNG: 

<img width="194" alt="image" src="https://github.com/Blargian/Embedded-Sorting-Algorithms/assets/41984034/ffe533b2-4239-4565-ab89-d19701f5c98d">

Due to the fact that there is only one RNG, we can model the driver implementation using the singleton design pattern. 

Getting the peripheral up and running is easy enough. From [UM1905](https://www.st.com/resource/en/user_manual/um1905-description-of-stm32f7-hal-and-lowlayer-drivers-stmicroelectronics.pdf) we are instructed that we need to: 

1. Enable the RNG controller clock using `__HAL_RCC_RNG_CLK_ENABLE()` macro in HAL_RNG_MspInit().
2. Activate the RNG peripheral using `HAL_RNG_Init()` function.
3. Wait until the 32 bit Random Number Generator contains a valid random data using (polling/interrupt)
mode.
4. Get the 32 bit random number using HAL_RNG_GenerateRandomNumber() function.

`Result RandomNumberGenerator::imp_init(void) {`

	`if(m_eInitState)`
		`return OK;`

	`__HAL_RCC_RNG_CLK_ENABLE();`
	`__HAL_RCC_RNG_FORCE_RESET();`
	`__HAL_RCC_RNG_RELEASE_RESET();`

	`m_sHandle.Instance = RNG;`
	`if (HAL_RNG_Init(&m_sHandle) != HAL_OK) {`
		`__HAL_RCC_RNG_CLK_DISABLE();`
		`return Fail;`
	`}`

	`m_eInitState = Initialized;`

	`return OK;`
`};`

In the above code the `__HAL_RCC_RNG_FORCE_RESET()` macro is used to reset the RNG (Random Number Generator) peripheral. This is typically done after enabling the peripheral clock with `__HAL_RCC_RNG_CLK_ENABLE()` to ensure that the peripheral starts in a known state. 