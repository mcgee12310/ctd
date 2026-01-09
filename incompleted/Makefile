SHELL = /bin/sh

OBJS = scanner.o reader.o charcode.o token.o error.o
CFLAGS = -Wall -g
CC = gcc
INCLUDES =
LIBS = -lm

scanner: ${OBJS}
	${CC} ${CFLAGS} ${INCLUDES} -o $@ ${OBJS} ${LIBS}

clean:
	rm -f *.o scanner

.c.o:
	${CC} ${CFLAGS} ${INCLUDES} -c $<
