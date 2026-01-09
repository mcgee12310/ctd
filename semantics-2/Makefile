CC = gcc
CFLAGS = -Wall -g
LDFLAGS = 

# Target executable
TARGET = compiler.exe

# Source files
SOURCES = main.c \
          charcode.c \
          debug.c \
          error.c \
          parser.c \
          reader.c \
          scanner.c \
          semantics.c \
          symtab.c \
          token.c

# Object files
OBJECTS = $(SOURCES:.c=.o)

# Header files
HEADERS = charcode.h \
          debug.h \
          error.h \
          parser.h \
          reader.h \
          scanner.h \
          semantics.h \
          symtab.h \
          token.h

# Default target
all: $(TARGET)

# Link the executable
$(TARGET): $(OBJECTS)
	$(CC) $(LDFLAGS) -o $(TARGET) $(OBJECTS)
	@echo Build complete: $(TARGET)

# Compile source files to object files
%.o: %.c $(HEADERS)
	$(CC) $(CFLAGS) -c $< -o $@

# Clean build artifacts
clean:
	@if exist *.o del /Q *.o
	@if exist $(TARGET) del /Q $(TARGET)
	@echo Clean complete

# Clean and rebuild
rebuild: clean all

# Run tests
test: $(TARGET)
	@echo Running test examples...
	@for %%f in (tests\example*.kpl) do (
		@echo.
		@echo === Testing %%f ===
		@$(TARGET) "%%f"
	)

# Run a specific test
run-test: $(TARGET)
	@if "$(FILE)"=="" (
		@echo Usage: make run-test FILE=tests\example1.kpl
	) else (
		@$(TARGET) "$(FILE)"
	)

# Display help
help:
	@echo Available targets:
	@echo   all       - Build the compiler (default)
	@echo   clean     - Remove build artifacts
	@echo   rebuild   - Clean and build
	@echo   test      - Run all test files
	@echo   run-test  - Run a specific test (FILE=tests\example1.kpl)
	@echo   help      - Display this help message

.PHONY: all clean rebuild test run-test help
