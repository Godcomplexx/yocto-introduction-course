CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc

.PHONY: all clean

all: hello libmessage.so

hello: main.o libmessage.so
	$(CC) -o hello main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o

main.o: main.c message.h
	$(CC) -Wall -Wextra -c main.c -o main.o

message.o: message.c message.h
	$(CC) -Wall -Wextra -fPIC -c message.c -o message.o

clean:
	rm -f hello libmessage.so main.o message.o