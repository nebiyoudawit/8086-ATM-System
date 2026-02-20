# 8086 ATM System

An ATM (Automated Teller Machine) simulation written in 8086 Assembly language, featuring basic banking operations with enhanced security.

## Features

- **User Authentication**: 4-digit PIN verification with attempt limits
- **Check Balance**: View current account balance
- **Withdraw Cash**: Withdraw funds with balance validation
- **Deposit Funds**: Add money to account
- **Change PIN**: Update account PIN with confirmation
- **Multiple Accounts**: Supports 5 predefined accounts
- **Color Interface**: Blue background with yellow text for better visibility

## Requirements

- EMU8086 emulator (or compatible 8086 assembler/emulator)
- DOS environment or compatible system

## Installation

1. Download and install EMU8086 from the official website
2. Save the code as `ATM.ASM`
3. Assemble and run the program in EMU8086

## Usage

1. Launch EMU8086
2. Load the `ATM.ASM` file
3. Assemble the code (F5 or Assemble menu)
4. Run the program (F10 or Run menu)

### Sample Accounts

The system comes with 5 predefined accounts:

| PIN  | Balance | Name            |
|------|---------|-----------------|
| 1234 | $1000  | JOHN DOE       |
| 5678 | $2500  | JANE SMITH     |
| 1111 | $500   | BOB JOHNSON    |
| 2222 | $3000  | ALICE WILLIAMS |
| 3333 | $750   | CHARLIE BROWN  |

### Menu Options

1. **Check Balance**: Displays current account balance
2. **Withdraw Cash**: Prompts for withdrawal amount (must not exceed balance)
3. **Deposit Funds**: Prompts for deposit amount
4. **Change PIN**: Allows changing the 4-digit PIN with confirmation
5. **Exit ATM**: Logs out and returns to welcome screen

## Security Features

- PIN authentication with maximum 3 attempts
- Account lockout after failed attempts
- Input validation for amounts and PINs
- Secure PIN change with confirmation

## Technical Details

- Written in 8086 Assembly language
- Uses BIOS interrupts for screen manipulation and I/O
- Implements a simple database structure for account management
- Color text mode for enhanced user interface

## Limitations

- Fixed number of accounts (5)
- No persistent storage (data resets on restart)
- Text-based interface only
- Designed for educational purposes

## License

This project is for educational purposes only.