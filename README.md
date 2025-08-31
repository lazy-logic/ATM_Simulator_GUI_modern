# 🏧 ATM Simulator (GUI with Tkinter + ttkbootstrap)
<img width="397" height="320" alt="ATM_Simulator_v3" src="https://github.com/user-attachments/assets/77986688-c977-4a33-a868-adc173e6264e" />

A modern **ATM Simulator GUI** built with Python's Tkinter and styled with *ttkbootstrap (Material Design theme)*.  
It supports **checking balance, deposits, withdrawals, transfers**, and generates a **receipt slip** when the session ends.

---

 Features
- Modern Material Design look using [ttkbootstrap](https://ttkbootstrap.readthedocs.io/).  
- Account number login (dummy accounts preloaded).  
- Deposit / Withdraw / Transfer money interactively.  
- Real-time balance updates for each account.  
- Printable ATM receipt at the end of the session, saved as `atm_receipt.txt`.  
- Background image support (optional).  

---

## Requirements

Make sure you have Python 3.8+ installed, then install the dependencies:

```bash
pip install pillow ttkbootstrap
```

## Usage

To run the ATM Simulator, execute the `main.py` script:

```bash
python main.py
```

This will launch the GUI where you can interact with the ATM.

## Project Structure

- **`main.py`**: The main entry point of the application. It contains the GUI code and the ATM logic.
- **`atm-bg.jpg`**: The background image used in the GUI.
- **`atm_receipt.txt`**: The receipt file generated after each session.

> [!NOTE]
> The files `commands.py`, `accounts.py`, and `accounts.csv` are not used in the current version of the application and can be safely removed.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
