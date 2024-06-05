Welcome to the Nucleo-G431_UART_IT_Idle wiki!

### This project will show you how to use **HAL_UARTEx_ReceiveToIdle_IT** and **HAL_UARTEx_RxEventCallback** to receive variable length data packets.
1. This will show you how to create a UART data structure.
2. Create a queue buffer to hold multiple messages to be parse in main while loop.
3. This will show you several ways to receive different kinds of messages/commands and to parse them. It shows how you can acknowledge the message/command or return a parameter value.

### Creating a new STM32 Project
...

### The UART data structure
Here is the data structure break down
```
#define UART_IT_IDLE_DATA_SIZE 128
#define UART_IT_IDLE_QUEUE_SIZE 8

typedef struct
{
	uint32_t size; // move to top to byte align
	uint8_t data[UART_IT_IDLE_DATA_SIZE];
}UART_IT_IDLE_Data_t; // this is used in queue structure

typedef struct
{
	UART_HandleTypeDef *huart;
	struct
	{
		UART_IT_IDLE_Data_t queue[UART_IT_IDLE_QUEUE_SIZE];
		UART_IT_IDLE_Data_t *msgToParse;
		RING_BUFF_STRUCT ptr;
		uint32_t queueSize;
		uint32_t IT_dataSize; // the maximum data length you are expecting.
		HAL_StatusTypeDef hal_status;
	}rx;
	struct
	{
		UART_IT_IDLE_Data_t queue[UART_IT_IDLE_QUEUE_SIZE];
		RING_BUFF_STRUCT ptr;
		uint32_t queueSize;
	}tx;
}UART_IT_IDLE_Queue_t;
```

### Creating the UART variable
Here we declare a new variable and assign some parameters to it.
1. The **IT_dataSize** is the maximum data packet size you'll ever expect.
2. 
```
UART_IT_IDLE_Queue_t uart2 =
{
	.huart = &huart2,
	.rx.queueSize = UART_IT_IDLE_QUEUE_SIZE,
	.tx.queueSize = UART_IT_IDLE_QUEUE_SIZE,
	.rx.IT_dataSize = 36
};
```

# Document under construction