# Best Clinic — Clinic Management System

A menu-driven clinic management system written in pure **Python** (no external libraries). Receptionists, doctors, nurses and patients each get their own menu, and all records are stored in text files.

Group assignment for the **Python Programming** module, Asia Pacific University.

## Roles and features

| Role | Can do |
|---|---|
| **Receptionist** | Register patients, doctors and nurses; update their details; schedule appointments; process payments |
| **Doctor** | View patients' medical records and treatment history, update records, view appointments, block/unblock time slots |
| **Nurse** | View doctors' appointments, record patient observations, view prescriptions, administer medicine |
| **Patient** | View personal medical records and appointments, update personal details, view payment history |

## Sample run

```text
============================
Welcome to Best Clinic!
============================
1.Receptionist
2.Doctor
3.Nurse
4.Patient
5.Leave
Enter Your Role:
```

## Run it

Requires Python 3.10 or later (uses `match` statements). From the repository root:

```bash
python main.py
```

Sample accounts are stored in `doctor.txt`, `nurse.txt` and `patient.txt` (format: `id/#name/#password/#phone`).

## Project structure

```
main.py            role selection menu
receptionist.py    receptionist features
doctor.py          doctor features
nurse.py           nurse features
patient.py         patient features
fileManager.py     shared read/write helpers for the text-file "database"
```

## My contributions

I built the **Nurse module** (`nurse.py` — appointments view, patient observations, prescriptions and medicine administration) and worked on the shared file helpers (`fileManager.py`).

## Team

- Yap Hao Yu — [@Yuyu9487](https://github.com/Yuyu9487)
- Kaw Wen Xuan — Ayatsuki
- Guan Wui Xuan — [@GUANWUIXUAN](https://github.com/GUANWUIXUAN)
- Me — [@Coolman18181818](https://github.com/Coolman18181818)

The full commit history from the original team repository is preserved.
