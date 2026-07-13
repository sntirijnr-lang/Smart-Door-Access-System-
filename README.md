# Smart Door Access System for UMaT Admin Staff

This repository contains a Python implementation of a **Smart Door Access System** developed for the Dean of ORIC, UMaT. The system manages staff access codes securely using encapsulation and property decorators.

## Project Overview

The goal of this project is to create a secure `Staff` class that protects sensitive access codes from direct modification while allowing authorized viewing and controlled updates.

## Key Features

- **Encapsulation**: Uses private attributes (`__access_code`) to hide sensitive data.
- **Property Decorators**: Implements `@property` for getters and setters to provide a clean, Pythonic interface.
- **Data Validation**: Ensures that new access codes meet specific length requirements before being updated.
- **Information Display**: A dedicated method to view staff details.

## Technical Requirements

The `Staff` class is built with the following specifications:

- `s_name`: A public attribute for the staff member's name.
- `__access_code`: A private attribute to store the security code.
- **Getter**: An authorized method to view the access code.
- **Setter**: A validation method to update the code only if it meets the required length.
