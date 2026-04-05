all: run

build:
	mkdir -p build
	cd build && cmake .. && make

run: build
	./first_SFML_project

clean:
	rm -rf build
	rm -f first_SFML_project

.PHONY: all build run clean fclean
