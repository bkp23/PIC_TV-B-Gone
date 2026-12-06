# Makefile for building TV-B-Gone for the PIC24F08KA101 with Microchip XC16.
# Usage:  make                         (xc16-gcc must be on your PATH)
#         make XC16_DIR=/opt/microchip/xc16/v2.10/bin
#         make clean

MCU      = 24F08KA101
TARGET   = TV-B-Gone
OBJS     = main.o WORLDcodes.o

XC16_DIR ?=
ifneq ($(XC16_DIR),)
  BIN = $(XC16_DIR)/
endif
CC = $(BIN)xc16-gcc
HX = $(BIN)xc16-bin2hex
RM = rm -f

CFLAGS  = -mcpu=$(MCU) -g -Wall -Os
LDFLAGS = -mcpu=$(MCU) -Wl,-Tp$(MCU).gld,-Map=$(TARGET).map,--report-mem

all : $(TARGET).hex

$(TARGET).hex : $(TARGET).elf
	$(HX) $<

$(TARGET).elf : $(OBJS)
	$(CC) $(OBJS) -o $@ $(LDFLAGS)

%.o : %.c main.h
	$(CC) $(CFLAGS) -c $< -o $@

clean :
	$(RM) $(OBJS) $(TARGET).elf $(TARGET).hex $(TARGET).map

.PHONY : all clean
