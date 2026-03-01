CC      = gcc
LEX     = flex
YACC    = bison
CFLAGS  = -g -Wall -Wno-unused-function -Wno-unused-variable

TARGET  = minicompiler

OBJS = lex.yy.o parser.tab.o main.o ast.o symtab.o semantic.o codegen.o tac.o

# Default target
all: $(TARGET)

# Link executable
$(TARGET): $(OBJS)
	$(CC) $(CFLAGS) -o $(TARGET) $(OBJS) -lm

# -----------------------------
# FLEX
# -----------------------------
lex.yy.c: scanner.l parser.tab.h
	$(LEX) scanner.l

lex.yy.o: lex.yy.c parser.tab.h ast.h
	$(CC) $(CFLAGS) -c lex.yy.c

# -----------------------------
# BISON
# -----------------------------
parser.tab.c parser.tab.h: parser.y
	$(YACC) -d parser.y

parser.tab.o: parser.tab.c ast.h
	$(CC) $(CFLAGS) -c parser.tab.c

# -----------------------------
# OTHER SOURCE FILES
# -----------------------------
main.o: main.c ast.h semantic.h codegen.h tac.h
	$(CC) $(CFLAGS) -c main.c

ast.o: ast.c ast.h
	$(CC) $(CFLAGS) -c ast.c

symtab.o: symtab.c symtab.h
	$(CC) $(CFLAGS) -c symtab.c

semantic.o: semantic.c semantic.h ast.h symtab.h
	$(CC) $(CFLAGS) -c semantic.c

codegen.o: codegen.c codegen.h ast.h symtab.h tac.h
	$(CC) $(CFLAGS) -c codegen.c

tac.o: tac.c tac.h ast.h
	$(CC) $(CFLAGS) -c tac.c

# -----------------------------
# CLEAN
# -----------------------------
clean:
	rm -f $(TARGET) $(OBJS) lex.yy.c parser.tab.c parser.tab.h *.s *.tac

# -----------------------------
# TESTING
# -----------------------------
test: $(TARGET)
	./$(TARGET) test_complete_working.c test.s
	@echo "\n=== Generated MIPS Code ==="
	@cat test.s

test_errors: $(TARGET)
	./$(TARGET) test_semantic_errors.c errors.s || true

.PHONY: all clean test test_errors