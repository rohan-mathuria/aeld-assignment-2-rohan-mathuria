CFLAGS := -Wall
CROSS_COMPILE ?=
CC := $(CROSS_COMPILE)gcc

.PHONY: all clean

all: writer

writer: writer.o
	$(CC) $(CFLAGS) -o writer writer.o

writer.o: writer.c
	$(CC) $(CFLAGS) -c writer.c -o writer.o

clean:
	rm -f writer *.o
