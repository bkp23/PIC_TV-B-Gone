# Makefile for building TV-B-Gone for the PIC24F04KA200 with Microchip XC16.
# Usage:  make                         (xc16-gcc must be on your PATH)
#         make XC16_DIR=/opt/microchip/xc16/v2.10/bin
#         make clean

MCU      = 24F04KA200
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
# --no-data-init: this 4 KB part has no room for the RAM-initialisation startup
# code, so the firmware must not rely on initialised or zeroed global variables
# (keep tables const so they stay in flash).
LDFLAGS = -mcpu=$(MCU) -Wl,-Tp$(MCU).gld,--no-data-init,-Map=$(TARGET).map,--report-mem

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
