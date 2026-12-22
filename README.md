# NFC-Style Wireless Link with BASK (LabVIEW, USRP)

LabVIEW files for a digital passband link modelled on NFC: binary amplitude shift keying (BASK) with raised-cosine pulse shaping, run on USRP software-defined radios.

| File | Role |
|---|---|
| `usrp/student_source.vi` | Bit source |
| `usrp/student_modulate.vi` | Modulator |
| `usrp/student_transmitter.vi` | Transmitter |
| `usrp/student_receiver.vi` | Receiver |
| `usrp/student_error_detect.vit` | Error detection template |

The project also included a MATLAB study of BER against SNR over AWGN, Rayleigh and Rician channels. That code is not in this repository.

Open the files in LabVIEW with the NI-USRP driver. They build on templates supplied by the course.

Team: Rghda Salah, Nada Nabil, Tasneem Muhammed. Wireless Communications course (CIE 437), Fall 2024.
