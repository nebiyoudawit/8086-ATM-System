; ATM SYSTEM FOR 8086 WITH ENHANCED FEATURES
; Save as ATM.ASM and run in EMU8086

.MODEL SMALL
.STACK 100H
.DATA
    ; Account database: [PIN(2), Balance(2), Account Name(16)] for 5 accounts
    ACCOUNTS DW 1234, 1000  ; Account 1: PIN=1234, Balance=$1000
             DB 'JOHN DOE        $'  ; Account holder name
             DW 5678, 2500  ; Account 2: PIN=5678, Balance=$2500
             DB 'JANE SMITH      $'  ; Account holder name
             DW 1111, 500   ; Account 3: PIN=1111, Balance=$500
             DB 'BOB JOHNSON     $'  ; Account holder name
             DW 2222, 3000  ; Account 4: PIN=2222, Balance=$3000
             DB 'ALICE WILLIAMS  $'  ; Account holder name
             DW 3333, 750   ; Account 5: PIN=3333, Balance=$750
             DB 'CHARLIE BROWN   $'  ; Account holder name
             
    ACCOUNT_SIZE EQU 20     ; Size of each account record (2+2+16)
    ACCOUNT_COUNT EQU 5     ; Number of accounts
    CURRENT_ACCOUNT DW ?    ; Currently selected account index
    CURRENT_BALANCE DW ?    ; Balance of current account
    CURRENT_NAME DB 16 DUP('$') ; Name of current account holder
    
    ; Messages
    WELCOME_MSG    DB '          8086 ATM SYSTEM          ', 13, 10, 13, 10, '$'
    ENTER_PIN_MSG  DB '    ENTER YOUR 4-DIGIT PIN:        ', 13, 10, '$'
    INVALID_PIN_MSG DB '    INVALID PIN! TRY AGAIN.        ', 13, 10, '$'
    ACCESS_DENIED_MSG DB ' ACCESS DENIED! TOO MANY FAILED ATTEMPTS. ', 13, 10, '$'
    WELCOME_USER   DB '   WELCOME, $'
    
    MAIN_MENU      DB 13, 10, '          ATM MAIN MENU         ', 13, 10, 13, 10
                   DB '        1. CHECK BALANCE        ', 13, 10
                   DB '        2. WITHDRAW CASH        ', 13, 10
                   DB '        3. DEPOSIT FUNDS        ', 13, 10
                   DB '        4. CHANGE PIN           ', 13, 10
                   DB '        5. EXIT ATM             ', 13, 10, 13, 10
                   DB '    SELECT AN OPTION (1-5):     ', 13, 10, '$'
              
    BALANCE_MSG    DB 13, 10, '      YOUR CURRENT BALANCE:     ', 13, 10, 13, 10, '$'
    WITHDRAW_MSG   DB 13, 10, '    ENTER AMOUNT TO WITHDRAW:   ', 13, 10, '$'
    DEPOSIT_MSG    DB 13, 10, '     ENTER AMOUNT TO DEPOSIT:   ', 13, 10, '$'
    NEW_PIN_MSG    DB 13, 10, '     ENTER NEW 4-DIGIT PIN:     ', 13, 10, '$'
    CONFIRM_PIN_MSG DB 13, 10, '    CONFIRM NEW 4-DIGIT PIN:   ', 13, 10, '$'
    PIN_MISMATCH_MSG DB 13, 10, '      PINS DO NOT MATCH!       ', 13, 10, '$'
    PIN_CHANGED_MSG DB 13, 10, '     PIN CHANGED SUCCESSFULLY  ', 13, 10, '$'
    
    INSUFFICIENT_MSG DB 13, 10, '   ERROR: INSUFFICIENT FUNDS!   ', 13, 10, '$'
    SUCCESS_MSG    DB 13, 10, '    TRANSACTION SUCCESSFUL!     ', 13, 10, '$'
    INVALID_OPTION_MSG DB 13, 10, '   INVALID OPTION SELECTED!   ', 13, 10, '$'
    GOODBYE_MSG    DB 13, 10, ' THANK YOU FOR USING OUR ATM!   ', 13, 10, '$'
    CONTINUE_MSG   DB 13, 10, '    PRESS ANY KEY TO CONTINUE   ', 13, 10, '$'
    
    ; Input buffers
    PIN_INPUT DB 5, ?, 5 DUP('$')      ; Buffer for PIN input
    NEW_PIN_INPUT DB 5, ?, 5 DUP('$')  ; Buffer for new PIN input
    CONFIRM_PIN_INPUT DB 5, ?, 5 DUP('$') ; Buffer for PIN confirmation
    AMOUNT_INPUT DB 6, ?, 6 DUP('$')   ; Buffer for amount input
    OPTION_INPUT DB 2, ?, 2 DUP('$')   ; Buffer for menu option

.CODE
START:
    MOV AX, @DATA
    MOV DS, AX
    
    ; Set video mode to 80x25 with color
    MOV AX, 0003H
    INT 10H
    
    ; Set color mode (blue background, yellow text)
    MOV AX, 0600H
    MOV BH, 1EH    ; Yellow on blue
    MOV CX, 0000H
    MOV DX, 184FH
    INT 10H
    
ATM_RESTART:
    ; Display welcome screen
    CALL CLEAR_SCREEN
    CALL DRAW_WELCOME_SCREEN
    
    ; Authenticate user
    CALL AUTHENTICATE
    CMP AX, 1
    JE MAIN_LOOP
    
    ; If authentication failed
    CALL CLEAR_SCREEN
    MOV AH, 09H
    LEA DX, ACCESS_DENIED_MSG
    INT 21H
    
    CALL WAIT_FOR_KEY
    JMP EXIT_PROGRAM
    
MAIN_LOOP:
    ; Display main menu
    CALL CLEAR_SCREEN
    CALL DISPLAY_MENU
    
    ; Get user selection
    CALL GET_OPTION
    
    ; Process selection
    CMP AL, '1'
    JE CHECK_BALANCE
    CMP AL, '2'
    JE WITHDRAW_CASH
    CMP AL, '3'
    JE DEPOSIT_FUNDS
    CMP AL, '4'
    JE CHANGE_PIN
    CMP AL, '5'
    JE EXIT_ATM
    JMP INVALID_OPTION
    
CHECK_BALANCE:
    CALL SHOW_BALANCE
    JMP MAIN_LOOP
    
WITHDRAW_CASH:
    CALL WITHDRAW
    JMP MAIN_LOOP
    
DEPOSIT_FUNDS:
    CALL DEPOSIT
    JMP MAIN_LOOP
    
CHANGE_PIN:
    CALL CHANGE_USER_PIN
    JMP MAIN_LOOP
    
INVALID_OPTION:
    CALL CLEAR_SCREEN
    MOV AH, 09H
    LEA DX, INVALID_OPTION_MSG
    INT 21H
    CALL WAIT_FOR_KEY
    JMP MAIN_LOOP
    
EXIT_ATM:
    CALL CLEAR_SCREEN
    MOV AH, 09H
    LEA DX, GOODBYE_MSG
    INT 21H
    CALL WAIT_FOR_KEY
    JMP ATM_RESTART  ; Changed from EXIT_PROGRAM to ATM_RESTART
    
EXIT_PROGRAM:
    ; Clear screen
    MOV AX, 0003H
    INT 10H
    
    MOV AH, 4CH
    INT 21H

; PROCEDURES

; Clear screen with color
CLEAR_SCREEN PROC
    MOV AX, 0600H
    MOV BH, 1EH    ; Yellow text on blue background
    MOV CX, 0000H
    MOV DX, 184FH
    INT 10H
    
    ; Set cursor to top
    MOV AH, 02H
    MOV BH, 00H
    MOV DH, 0
    MOV DL, 0
    INT 10H
    RET
CLEAR_SCREEN ENDP

; Draw welcome screen
DRAW_WELCOME_SCREEN PROC
    MOV AH, 09H
    LEA DX, WELCOME_MSG
    INT 21H
    
    LEA DX, ENTER_PIN_MSG
    INT 21H
    RET
DRAW_WELCOME_SCREEN ENDP

; Wait for key press
WAIT_FOR_KEY PROC
    MOV AH, 09H
    LEA DX, CONTINUE_MSG
    INT 21H
    
    MOV AH, 07H
    INT 21H
    RET
WAIT_FOR_KEY ENDP

; Authenticate user with PIN
AUTHENTICATE PROC
    MOV CX, 3 ; Allow 3 attempts
    
AUTH_LOOP:
    PUSH CX
    
    CALL CLEAR_SCREEN
    CALL DRAW_WELCOME_SCREEN
    
    ; Get PIN input
    MOV AH, 0AH
    LEA DX, PIN_INPUT
    INT 21H
    
    ; Convert input to number
    CALL CONVERT_PIN_TO_NUMBER
    MOV BX, AX ; Store entered PIN in BX
    
    ; Check against accounts
    MOV CX, ACCOUNT_COUNT
    MOV SI, 0
    
CHECK_ACCOUNTS:
    MOV AX, [ACCOUNTS + SI] ; Get PIN from account
    CMP AX, BX
    JE PIN_MATCH
    
    ADD SI, ACCOUNT_SIZE ; Move to next account
    LOOP CHECK_ACCOUNTS
    
    ; No match found
    CALL CLEAR_SCREEN
    MOV AH, 09H
    LEA DX, INVALID_PIN_MSG
    INT 21H
    CALL WAIT_FOR_KEY
    
    POP CX
    LOOP AUTH_LOOP
    
    ; All attempts failed
    MOV AX, 0
    RET
    
PIN_MATCH:
    ; Store current account index
    MOV AX, SI
    MOV BL, ACCOUNT_SIZE
    DIV BL
    MOV BYTE PTR CURRENT_ACCOUNT, AL
    
    ; Store current balance
    MOV AX, [ACCOUNTS + SI + 2] ; Get balance
    MOV CURRENT_BALANCE, AX
    
    ; Store account holder name
    LEA DI, CURRENT_NAME
    LEA BX, [ACCOUNTS + SI + 4] ; Point to name field
    MOV CX, 16
    COPY_NAME:
        MOV AL, [BX]
        MOV [DI], AL
        INC BX
        INC DI
        LOOP COPY_NAME
    
    ; Display welcome message with user name
    CALL CLEAR_SCREEN
    MOV AH, 09H
    LEA DX, WELCOME_USER
    INT 21H
    LEA DX, CURRENT_NAME
    INT 21H
    CALL WAIT_FOR_KEY
    
    POP CX ; Clean up stack
    MOV AX, 1 ; Success
    RET
AUTHENTICATE ENDP

; Convert PIN string to number
CONVERT_PIN_TO_NUMBER PROC
    LEA SI, PIN_INPUT + 2 ; Point to input string
    MOV CX, 4 ; 4 digits
    MOV AX, 0 ; Initialize result
    
CONVERT_LOOP:
    MOV BL, [SI]
    SUB BL, '0' ; Convert ASCII to digit
    MOV BH, 0
    
    ; Multiply by 10
    MOV DX, 10
    MUL DX      ; AX = AX * 10
    ADD AX, BX ; Add new digit
    
    INC SI
    LOOP CONVERT_LOOP
    
    RET
CONVERT_PIN_TO_NUMBER ENDP

; Convert new PIN string to number
CONVERT_NEW_PIN_TO_NUMBER PROC
    LEA SI, NEW_PIN_INPUT + 2 ; Point to input string
    MOV CX, 4 ; 4 digits
    MOV AX, 0 ; Initialize result
    
CONVERT_NEW_LOOP:
    MOV BL, [SI]
    SUB BL, '0' ; Convert ASCII to digit
    MOV BH, 0
    
    ; Multiply by 10
    MOV DX, 10
    MUL DX      ; AX = AX * 10
    ADD AX, BX ; Add new digit
    
    INC SI
    LOOP CONVERT_NEW_LOOP
    
    RET
CONVERT_NEW_PIN_TO_NUMBER ENDP

; Display main menu
DISPLAY_MENU PROC
    MOV AH, 09H
    LEA DX, MAIN_MENU
    INT 21H
    RET
DISPLAY_MENU ENDP

; Get menu option from user
GET_OPTION PROC
    MOV AH, 0AH
    LEA DX, OPTION_INPUT
    INT 21H
    
    LEA SI, OPTION_INPUT + 2
    MOV AL, [SI] ; Get first character
    RET
GET_OPTION ENDP

; Show current balance
SHOW_BALANCE PROC
    CALL CLEAR_SCREEN
    
    ; Display balance message
    MOV AH, 09H
    LEA DX, BALANCE_MSG
    INT 21H
    
    ; Display currency symbol and amount
    MOV AH, 02H
    MOV DL, '$'
    INT 21H
    
    MOV AX, CURRENT_BALANCE
    CALL DISPLAY_NUMBER
    
    ; Wait for key press
    CALL WAIT_FOR_KEY
    
    RET
SHOW_BALANCE ENDP

; Withdraw cash
WITHDRAW PROC
    CALL CLEAR_SCREEN
    
    ; Display withdrawal message
    MOV AH, 09H
    LEA DX, WITHDRAW_MSG
    INT 21H
    
    ; Get amount input
    CALL GET_AMOUNT
    MOV BX, AX ; Store amount in BX
    
    ; Check if sufficient funds
    MOV AX, CURRENT_BALANCE
    CMP AX, BX
    JL INSUFFICIENT_FUNDS
    
    ; Update balance
    SUB AX, BX
    MOV CURRENT_BALANCE, AX
    
    ; Update account in database
    MOV AL, BYTE PTR CURRENT_ACCOUNT
    MOV AH, 0
    MOV DL, ACCOUNT_SIZE
    MUL DL
    MOV SI, AX
    MOV [ACCOUNTS + SI + 2], AX
    
    ; Display success message
    MOV AH, 09H
    LEA DX, SUCCESS_MSG
    INT 21H
    
    CALL WAIT_FOR_KEY
    RET
    
INSUFFICIENT_FUNDS:
    MOV AH, 09H
    LEA DX, INSUFFICIENT_MSG
    INT 21H
    
    CALL WAIT_FOR_KEY
    RET
WITHDRAW ENDP

; Deposit funds
DEPOSIT PROC
    CALL CLEAR_SCREEN
    
    ; Display deposit message
    MOV AH, 09H
    LEA DX, DEPOSIT_MSG
    INT 21H
    
    ; Get amount input
    CALL GET_AMOUNT
    MOV BX, AX ; Store amount in BX
    
    ; Update balance
    MOV AX, CURRENT_BALANCE
    ADD AX, BX
    MOV CURRENT_BALANCE, AX
    
    ; Update account in database
    MOV AL, BYTE PTR CURRENT_ACCOUNT
    MOV AH, 0
    MOV DL, ACCOUNT_SIZE
    MUL DL
    MOV SI, AX
    MOV [ACCOUNTS + SI + 2], AX
    
    ; Display success message
    MOV AH, 09H
    LEA DX, SUCCESS_MSG
    INT 21H
    
    CALL WAIT_FOR_KEY
    RET
DEPOSIT ENDP

; Change user PIN
CHANGE_USER_PIN PROC
    CALL CLEAR_SCREEN
    
    ; Get new PIN
    MOV AH, 09H
    LEA DX, NEW_PIN_MSG
    INT 21H
    
    MOV AH, 0AH
    LEA DX, NEW_PIN_INPUT
    INT 21H
    
    ; Get PIN confirmation
    MOV AH, 09H
    LEA DX, CONFIRM_PIN_MSG
    INT 21H
    
    MOV AH, 0AH
    LEA DX, CONFIRM_PIN_INPUT
    INT 21H
    
    ; Check if PINs match
    LEA SI, NEW_PIN_INPUT + 2
    LEA DI, CONFIRM_PIN_INPUT + 2
    MOV CX, 4
    COMPARE_PINS:
        MOV AL, [SI]
        MOV BL, [DI]
        CMP AL, BL
        JNE PIN_MISMATCH
        INC SI
        INC DI
        LOOP COMPARE_PINS
    
    ; Convert new PIN to number
    CALL CONVERT_NEW_PIN_TO_NUMBER
    MOV BX, AX ; Store new PIN in BX
    
    ; Update PIN in database
    MOV AL, BYTE PTR CURRENT_ACCOUNT
    MOV AH, 0
    MOV DL, ACCOUNT_SIZE
    MUL DL
    MOV SI, AX
    MOV [ACCOUNTS + SI], BX
    
    ; Display success message
    MOV AH, 09H
    LEA DX, PIN_CHANGED_MSG
    INT 21H
    
    CALL WAIT_FOR_KEY
    RET
    
PIN_MISMATCH:
    MOV AH, 09H
    LEA DX, PIN_MISMATCH_MSG
    INT 21H
    
    CALL WAIT_FOR_KEY
    RET
CHANGE_USER_PIN ENDP

; Get amount from user
GET_AMOUNT PROC
    MOV AH, 0AH
    LEA DX, AMOUNT_INPUT
    INT 21H
    
    ; Convert input to number
    LEA SI, AMOUNT_INPUT + 2
    MOV CX, 0
    MOV AX, 0
    
CONVERT_AMOUNT:
    MOV BL, [SI]
    CMP BL, 13 ; Check for carriage return (end of input)
    JE DONE_CONVERSION
    
    SUB BL, '0' ; Convert ASCII to digit
    MOV BH, 0
    
    ; Multiply by 10
    MOV DX, 10
    MUL DX      ; AX = AX * 10
    ADD AX, BX ; Add new digit
    
    INC SI
    JMP CONVERT_AMOUNT
    
DONE_CONVERSION:
    RET
GET_AMOUNT ENDP

; Display number in AX
DISPLAY_NUMBER PROC
    PUSH AX
    PUSH BX
    PUSH CX
    PUSH DX
    
    MOV CX, 0 ; Count digits
    MOV BX, 10 ; Divisor
    
PUSH_DIGITS:
    MOV DX, 0
    DIV BX ; AX = quotient, DX = remainder
    PUSH DX ; Push digit
    INC CX ; Count digits
    
    CMP AX, 0
    JNE PUSH_DIGITS
    
POP_DIGITS:
    POP DX
    ADD DL, '0' ; Convert to ASCII
    MOV AH, 02H
    INT 21H
    LOOP POP_DIGITS
    
    POP DX
    POP CX
    POP BX
    POP AX
    RET
DISPLAY_NUMBER ENDP

END START