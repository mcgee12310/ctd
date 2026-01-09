CC = gcc
CFLAGS = -Wall -g
LDFLAGS = 

# Source files
SOURCES = main.c reader.c charcode.c token.c scanner.c error.c parser.c debug.c semantics.c symtab.c
OBJECTS = $(SOURCES:.c=.o)
EXECUTABLE = semantics

# Phony targets
.PHONY: all clean run

# Default target
all: $(EXECUTABLE)

# Link object files into executable
$(EXECUTABLE): $(OBJECTS)
	$(CC) $(CFLAGS) $(LDFLAGS) -o $@ $^

# Compile source files into object files
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# Run the program
run: $(EXECUTABLE)
	./$(EXECUTABLE) tests/example1.kpl

# Clean up compiled files
clean:
	rm -f $(OBJECTS) $(EXECUTABLE)

# Help target
help:
	@echo "Available targets:"
	@echo "  all      - Build the semantics program (default)"
	@echo "  run      - Build and run with example1.kpl"
	@echo "  clean    - Remove compiled files"
	@echo "  help     - Show this help message"
