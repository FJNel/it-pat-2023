# Carbon Footprint Calculator

**Developer:** Johan Nel<br>
**Grade:** 12<br>
**School:** Hoërskool Secunda<br>
**Year:** 2023<br>
**Project Type:** IT PAT (Practical Assessment Task)<br>
**Language:** Delphi 2010<br>
**Database:** Microsoft Access (`CarbonFootprintDB.mdb`)

---

## Overview

For my Grade 12 IT PAT, I wrote a program to estimate the carbon footprint of the electricity you use. You can record electricity from the main grid and fuel used by a generator. If you know how much you paid for electricity but can't remember how many units you bought, the program can work that out as well.

[Application guide](docs/application-guide.md) · [FAQs](docs/application-guide.md#frequently-asked-questions) · [Facts and tips](docs/facts-and-tips.md) · [Project report](docs/documentation.md) · [All documentation](docs/README.md)

[Application guide (PDF)](IT%20PAT%202023%20Application%20Documentation.pdf) · [Project report (PDF)](IT%20PAT%202023%20Documentation.pdf)

---

## Running the Program

[Download Carbon Footprint Calculator for Windows (ZIP)](https://github.com/FJNel/it-pat-2023/releases/download/v1.0.0/Carbon-Footprint-Calculator-Windows.zip)

1. Extract the whole ZIP to a folder you can write to. You don't need Delphi.
2. Open `CarbonFootprint_p.exe` from that folder. Keep `CarbonFootprintDB.mdb` and the other files alongside it.
3. Log in as `DefaultUser` with the password `CarbonPAT!23`. The dashboard starts at 51.98 kg of CO₂e from four entries. Open **Tips** to compare your total with the other users.

### Sample accounts

All six accounts use `CarbonPAT!23`. Enter the username exactly as shown.

| Username | What to try |
| --- | --- |
| `DefaultUser` | Compare the two solar readings with the Eskom and generator entries. |
| `AlexBrown`, `SamSmith` | Compare the totals for two households with different electricity usage. |
| `SibuDeBruin`, `SibuNgubane` | Submit a first reading and watch the graph change. |
| `DemoAdmin` | Open the [Generation Method Viewer](docs/application-guide.md#view-database) to see the July and August 2023 entries. Use **Display All** to apply all three filters together. |

You can also sign up with fictional details and a test password. The program saves changes in `CarbonFootprintDB.mdb`, so make a copy first if you want to repeat the examples.

The electricity tariffs in [CalculateUnits](NormalUser_u.pas) are the ones I used for the 2023 project. The estimates use those prices and the emission values saved in the Access database.

---

## Calculating Your Carbon Footprint

### Electricity

Under **Main Grid Electricity**, enter the number of units and select the generation method. If you used a generator, select it under **Other Electricity Source** and enter the number of litres of fuel you used. You can add a generator if it isn't on the list.

![Electricity form with separate inputs for grid electricity and generator fuel](docs/media/electricity.png)

Check the date, select **Calculate** to see the estimate, then **Submit** to save the entry.

### Dashboard

The green line shows the emissions for each entry. The red line shows the running total. Select **Expand 📊** to see the graph on its own or **Tips** for suggestions on reducing your electricity usage.

![Dashboard with the list of entries, the carbon footprint in kilograms and the graph of individual and cumulative emissions](docs/media/dashboard.png)

### Administrator

In the **Generation Method Viewer**, you can filter entries by date, generation method or username. The last two users in the screenshot have just signed up, so their first entries show zero units.

![Electricity entries for three sample users in the Generation Method Viewer](docs/media/generation-method-viewer.png)

---

## Building from Source

1. Open [CarbonFootprint_p.dproj](CarbonFootprint_p.dproj) in Delphi 2010 on Windows.
2. Build and run the project from the project folder. Keep `CarbonFootprintDB.mdb`, `Countries.txt`, `Administrator.txt`, `imgHide.jpg`, `imgShow.jpg`, [Facts](Facts/) and [Help](Help/) in place.

---

## Project Files

- [NormalUser_u.pas](NormalUser_u.pas) contains the electricity calculations and draws the graph. [clsGenerator_u.pas](clsGenerator_u.pas) estimates fuel consumption from the generator's capacity, type and running time.
- [Admin_u.pas](Admin_u.pas) lets administrators update generators and emission values and view reports.
- [dmCarbonFootprint_u.pas](dmCarbonFootprint_u.pas) connects to `tblUsers`, `tblElectricity`, `tblEmission` and `tblGenerator`.
- [clsFactLoader_u.pas](clsFactLoader_u.pas) reads the text files in [Facts](Facts/) for the login screen and tips.

---

## Resources & References

- [Delphi Basics](https://www.delphibasics.co.uk/)
- Password encryption technique (Embarcadero article, no longer online)
- [Country list](https://gist.github.com/kalinchernev/486393efcca01623b18d)
