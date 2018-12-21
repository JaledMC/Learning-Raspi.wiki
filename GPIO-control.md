Overview
BCM vs BOARD
To use the GPIO pins two different numerations can be used: board(with the numerical position for each pin),
and BCM, the special numeration of broadcom. But this last form is not the same for every raspberry model




GPIO.cleanup()
When program finish, when using a keyboard interruption or normal end, ports used stay in their last state, and that can be dangerous, and the IDE shows a warning.
This method cleans all ports used before. Because of that, don’t use it at the beginning.


Use this template:

def main():
    while True:
        ...
        
if __name__ == '__main__':
    try:
        main()
    except KeyboardInterrupt:
        ...
        pass
    finally:
        GPIO.cleanup()