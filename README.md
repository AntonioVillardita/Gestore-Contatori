
![](preview%201.png)

![](preview%202.png)

![](preview%203.png)

# LAN Gaming Timer Manager

## Description

My very first project after entering the world of coding, initially experimenting with JavaScript and later moving on to Python.

The project originated from a friend's needs. As the owner of a LAN gaming café, he needed a tool to manage different customer sessions depending on the selected service and its predefined pricing.

The application was designed to manage customer names, track elapsed time with dynamic color indicators, and provide a control panel with dedicated buttons, including one to calculate the final price.

Partially developed with AI assistance, but always under my full supervision and with my direct involvement in the code.

## Usage example

When launched, the application initially displays a single **"NEW"** button. Clicking it allows you to create an unlimited number of independent timers.

Each timer is displayed in a row and consists of several components:

**1. Customer Identification**

An input field where you can enter a first name, last name, or any other text to identify an individual customer or group.

**2. Stopwatch**

Displays the elapsed time in `hh:mm:ss` format, starting from the moment the **"START"** button is pressed.

The timer's text color changes dynamically according to the elapsed time:

- **White:** Initial state, starting from 0.
- **Green:** Up to 30 minutes.
- **Orange:** Between 30 and 45 minutes.
- **Red:** From 60 minutes (1 hour) onwards.

**3. Control Panel**

A dedicated button that changes its label and functionality depending on the current timer state:

- **START:** Starts the timer.
- **PAUSE:** Pauses the timer.
- **RESUME:** Resumes the timer after pausing.

**4. Service Mode Menu**

A dropdown menu containing three predefined service options (workstations).

Each option represents the type of service selected by the customer and has a predefined price per minute (€/min), configurable by the owner.

**5. Calculate Button**

The **"CALCULATE"** button can be pressed at any time to calculate the current session cost.

The result is displayed in euros using the `€0.00` format.

**6. Price Display**

The price display is hidden by default when the application starts.

It only becomes visible after clicking the **"CALCULATE"** button, appearing next to it and showing the calculated final amount.

## Installation

**Python v3.7 or later is required.**  
[Update](https://www.python.org/downloads/)

**Update PIP:**

```bash
python -m pip install --upgrade pip
```

**Install the CustomTkinter Framework:**

```bash
pip install customtkinter
```

**If you already have it installed, update it using:**

```bash
pip install --upgrade customtkinter
```

**Install the Pillow library to support Custom Images and Logos:**

```bash
pip install Pillow
```
