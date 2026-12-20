# Carbon Footprint Calculator

Johan Nel, Grade 12, Hoërskool Secunda, 2023

[Planning document (PDF)](../IT%20PAT%202023%20Documentation.pdf) · [Application guide](application-guide.md)

This is my planning document. Some changes I made in the final program might not appear here.

- [Task 0. Research](#task-0-research)
- [Task 1. Task definition and users](#task-1-task-definition-and-users)
- [Task 2. Database design](#task-2-database-design)
- [Task 3. Data dictionary](#task-3-data-dictionary)
- [Task 4. Flow diagram and GUI](#task-4-flow-diagram-and-gui)
- [Task 5. Input, processing and output](#task-5-input-processing-and-output)
- [Extra information](#extra-information)
- [Declaration of authenticity](#declaration-of-authenticity)

## Task 0. Research

### Topic

The topic of my PAT is *Save our planet*. I will write a program that shows you your carbon footprint and how you can reduce it.

### Purpose of the program

I will use Delphi 2010 to write a program that allows administrators to set the carbon emissions for different devices and methods of generating electricity. Normal users will be able to view and update their carbon footprint and get tips on how to reduce it.

### Possible solution

When users register, the program will add them to the database. They can then log in and calculate their carbon footprint. Administrators will be able to add new generation methods and change the emission values for existing ones.

### Scope

You can only sign up, log in and view your information on the computer with the database. Your carbon footprint is an estimate.

## Task 1. Task definition and users

### Task 1A. Scenario and scope

My aim is to write a program that will inform people about climate change, let them calculate their carbon footprint based on electricity use and tell them how they can reduce it.

You will need to enter the number of units of electricity you used or the number of litres of fuel your generator consumed. The program will be able to calculate these values for you too if you don't know them off the top of your head.

Administrators will set the emission values, draw up score sheets and calculate the average carbon footprint of normal users.

I won't implement the following at this stage.

- Sending information to another computer, a web browser or a phone to sign up.
- Collecting live data from the internet. Users and administrators will need to enter emission values manually.
- Editing your details or entries after submitting them.

### Task 1B. User requirements

| Administrator | Description |
| --- | --- |
| Role | Sign up and log in to maintain emission values for the main grid and generators. |
| Activities | View the database, add and change emission values, calculate the average and retrieve each user's highest and lowest entries. Sort and print users' carbon footprints. |
| Value | When an emission value changes, an administrator can update it for everyone. Administrators can also compare the highest, lowest and average carbon footprints. |
| Limitations | Administrators cannot edit normal users' personal information. |

| Normal user | Description |
| --- | --- |
| Role | Sign up, log in and enter electricity units or litres of fuel. |
| Activities | Calculate and view a carbon footprint, add entries, compare the total with the average, see how it changes over time and get tips on reducing it. |
| Value | Users can see how much each entry contributes to their total and decide where to cut down. |
| Limitations | Users cannot edit their account details, view another person's records or change the emission values for existing generation methods. |

| Developer | Description |
| --- | --- |
| Role | Write and maintain the program, fix errors and help normal users and administrators. |
| Activities | Add features and update the database and text files when necessary. |
| Value | The developer can correct errors and make changes that the users can't make on the forms. |
| Limitations | There is no separate developer account. A developer using the program would sign in as an administrator. |

## Task 2. Database design

The database is [CarbonFootprintDB.mdb](../CarbonFootprintDB.mdb). In my original submission I included an example in Phase 1 and the working database in Phase 2. All fields below are required. Where two fields form the primary key, they identify a record together.

### tblUsers

| Field | Data type | Size or format | Key |
| --- | --- | --- | --- |
| Username | Short Text / String | 20 | Primary |
| Password | Short Text / String | 30 | |
| FirstName | Short Text / String | 15 | |
| LastName | Short Text / String | 15 | |
| BirthDate | Date | Short Date, yyyy/MM/dd | |
| Email | Short Text / String | 25 | |
| ContactNo | Short Text / String | 10 | |
| Country | Short Text / String | 30 | |
| Gender | Short Text / String | 1 | |
| UserType | Short Text / String | 1 | |

![Field descriptions and codes for gender and user type in Access](media/users-design.png)

![Three sample accounts in tblUsers, with A for the administrator and N for normal users](media/users-data.png)

I changed my date of birth and the contact details in this example and hid the passwords. The program uses `UserType` to decide which form to open after login.

### tblEmission

| Field | Data type | Size | Key |
| --- | --- | --- | --- |
| EmissionType | Short Text / String | 50 | Primary |
| CO2Emission | Number / Real | Single | |

![Emission type and CO₂e per unit](media/emission-design.png)

![Example emission values in the 2023 database](media/emission-data.png)

### tblGenerator

| Field | Data type | Size | Key |
| --- | --- | --- | --- |
| GenName | Short Text / String | 20 | Composite primary |
| GenBrand | Short Text / String | 20 | Composite primary |
| Type | Short Text / String | 10 | |
| Capacity | Number / Real | Single | |
| EmissionType | Short Text / String | 50 | Foreign |

![Generator field descriptions in Access](media/generator-design.png)

![Example generator names, brands, fuel types, capacities and emission types](media/generator-data.png)

### tblElectricity

| Field | Data type | Size or format | Key |
| --- | --- | --- | --- |
| Username | Short Text / String | 20 | Composite primary and foreign |
| Entry | Number / Integer | Byte | Composite primary |
| Emitted | Number / Real | Single | |
| Unit | Number / Integer | Integer | |
| EmissionType | Short Text / String | 50 | Foreign |
| EmissionAtSubmission | Number / Real | Single | |
| DateSubmitted | Date | Short Date, yyyy/MM/dd | |

![Electricity entry fields, including the emission value at the date of submission](media/electricity-design.png)

![Example calculations for the default account](media/electricity-data.png)

### Relationships

![Access relationships between users, electricity entries, emission values and generators](media/relationships.png)

- `Username` links each user to their electricity entries. Each entry number belongs to one user.
- `EmissionType` links a row in `tblEmission` to entries in `tblElectricity` and generators in `tblGenerator`.
- The combination of `GenName` and `GenBrand` identifies a generator.

### Database manipulation

The program adds the user's details to `tblUsers` at sign-up and checks them at login. It reads `tblElectricity` to draw the graph on the dashboard.

A normal user selects an emission type starting with **E** for grid electricity or **G** for a generator. Users can also add a generator to `tblGenerator`. Administrators can edit generators, add or edit emission types and draw up reports from `tblElectricity`.

## Task 3. Data dictionary

### Task 3A. Classes and objects

#### clsFactLoader | objFactLoader | TFactLoader

[clsFactLoader_u.pas](../clsFactLoader_u.pas) loads facts from a text file. I use random facts on the login and sign-up screens and a sequence of headings and tips on the normal user's screen. The object keeps track of the facts it has already returned. It works offline.

```pascal
const
  MaxFacts = 1000;
  NoFileErrorMsg = 'Error: No Facts Found';
var
  farrFacts: Array[1..MaxFacts] of String;
  farrUsedFacts: Array[1..MaxFacts] of Boolean;
  farrHeadings: Array[1..MaxFacts] of String;
  fFactCount: Integer;
  fLastUsed: Integer;
```

| Method | Processing |
| --- | --- |
| `constructor Create(sFile: String)` | Open the selected file, populate the arrays and initialise the counters. |
| `GetFact: String` | Choose an unused fact at random. Start again once all facts have been used. |
| `GetNextHeading: String` | Advance the index and return the next heading. |
| `GetNextFact: String` | Return the fact at that index. |
| `GetFactCount: Integer` | Return the number of facts loaded. |

<details>
<summary>Processing for TFactLoader</summary>

![Create checks that the file exists and opens it](media/open-facts.png)

![Initialising the counters and reading facts without headings](media/read-facts.png)

![Loading headings and tips, initialising the flags and closing the file](media/read-tips.png)

![GetFact selects an unused fact at random](media/random-fact.png)

![GetNextFact returns the current fact](media/next-fact.png)

![GetNextHeading advances the index and returns the heading](media/next-heading.png)

![GetFactCount returns the number of facts](media/fact-count.png)

</details>

#### clsGenerator | objGenerator | TGenerator

When a user selects or adds a generator on `tbsElectricity`, I use [clsGenerator_u.pas](../clsGenerator_u.pas) to identify the generator in the database, estimate how much fuel it used and calculate the CO₂e emitted. The object uses the database and the user's input.

```pascal
fName, fBrand, fType: String;
fCapacity, fEmissions: Real;
fConsumed: Integer;
```

| Method | Processing |
| --- | --- |
| `Create(sName, sBrand, sType: String; rCapacity, rEmissions: Real)` | Set the name, brand, fuel type, capacity and emissions. Start with zero litres consumed. |
| `CalculateEmissions: Real` | Multiply litres consumed by emissions per litre. |
| `SetConsumed(iLitres: Integer)` | Store the number of litres in `fConsumed`. |
| `GetConsumed: Integer` | Return the litres consumed. |
| `GetEmission: Real` | Return the emission value per litre. |
| `CreateEmissionType: String` | Build the emission type from the brand, name, capacity and first letter of the fuel type. |
| `ToString: String` | Format the generator details for the rich edit. |
| `CalculateLiters(iMin: Integer): Integer` | Use fuel type, capacity and running time in minutes to estimate litres consumed. Round up to the next whole litre. |

<details>
<summary>Processing for TGenerator</summary>

![Initialising the generator fields](media/create-generator.png)

![CalculateEmissions](media/calculate-emissions.png)

![SetConsumed](media/set-consumed.png)

![GetConsumed](media/get-consumed.png)

![GetEmission](media/get-emission.png)

![CreateEmissionType](media/emission-type.png)

![ToString](media/generator-info.png)

![CalculateLiters with consumption values for diesel, petrol, LP gas and natural gas](media/fuel-consumption.png)

</details>

### Task 3B. Text files

| File | Format and use |
| --- | --- |
| `Administrator.txt` | First name and surname. When the name entered at sign-up matches one on the list, the user can choose an administrator or normal account. |
| `Countries.txt` | One country per line, up to 30 characters each. The program sorts the list and loads the combo boxes when the form opens. I allowed for 250 countries. A developer can increase this limit. |
| `Facts\[FactFile].txt` | Facts for the login and sign-up screens, or headings and tips for the dashboard. |
| `Help\[HelpFile].txt` | Instructions for each Help button. I can update these files without changing the code. |

![Three names in Administrator.txt from the original project](media/administrators.png)

I added `Demo Admin` to the three names above. Enter `Demo` as your first name and `Admin` as your surname when you sign up with a new username. To skip registration, [log in as DemoAdmin](../README.md#sample-accounts).

![First three entries in Countries.txt](media/countries.png)

![Examples of facts about household electricity use](media/facts.png)

![Extract from the login help file](media/help.png)

[Administrator.txt](../Administrator.txt) contains four names in this copy of the project. They are Johan Nel, Pieter Coetzee, Anez Ferreira, Demo Admin.

<details>
<summary>Country list from the sign-up form (196 entries)</summary>

[Countries.txt](../Countries.txt)

| Initial | Countries |
| --- | --- |
| A | Afghanistan, Albania, Algeria, Andorra, Angola, Antigua & Deps, Argentina, Armenia, Australia, Austria, Azerbaijan |
| B | Bahamas, Bahrain, Bangladesh, Barbados, Belarus, Belgium, Belize, Benin, Bhutan, Bolivia, Bosnia Herzegovina, Botswana, Brazil, Brunei, Bulgaria, Burkina, Burundi |
| C | Cambodia, Cameroon, Canada, Cape Verde, Central African Rep, Chad, Chile, China, Colombia, Comoros, Congo, Congo {Democratic Rep}, Costa Rica, Croatia, Cuba, Cyprus, Czech Republic |
| D | Denmark, Djibouti, Dominica, Dominican Republic |
| E | East Timor, Ecuador, Egypt, El Salvador, Equatorial Guinea, Eritrea, Estonia, Ethiopia |
| F | Fiji, Finland, France |
| G | Gabon, Gambia, Georgia, Germany, Ghana, Greece, Grenada, Guatemala, Guinea, Guinea-Bissau, Guyana |
| H | Haiti, Honduras, Hungary |
| I | Iceland, India, Indonesia, Iran, Iraq, Ireland {Republic}, Israel, Italy, Ivory Coast |
| J | Jamaica, Japan, Jordan |
| K | Kazakhstan, Kenya, Kiribati, Korea North, Korea South, Kosovo, Kuwait, Kyrgyzstan |
| L | Laos, Latvia, Lebanon, Lesotho, Liberia, Libya, Liechtenstein, Lithuania, Luxembourg |
| M | Macedonia, Madagascar, Malawi, Malaysia, Maldives, Mali, Malta, Marshall Islands, Mauritania, Mauritius, Mexico, Micronesia, Moldova, Monaco, Mongolia, Montenegro, Morocco, Mozambique, Myanmar, {Burma} |
| N | Namibia, Nauru, Nepal, Netherlands, New Zealand, Nicaragua, Niger, Nigeria, Norway |
| O | Oman |
| P | Pakistan, Palau, Panama, Papua New Guinea, Paraguay, Peru, Philippines, Poland, Portugal |
| Q | Qatar |
| R | Romania, Russian Federation, Rwanda |
| S | Saint Vincent & the Grenadines, Samoa, San Marino, Sao Tome & Principe, Saudi Arabia, Senegal, Serbia, Seychelles, Sierra Leone, Singapore, Slovakia, Slovenia, Solomon Islands, Somalia, South Africa, South Sudan, Spain, Sri Lanka, St Kitts & Nevis, St Lucia, Sudan, Suriname, Swaziland, Sweden, Switzerland, Syria |
| T | Taiwan, Tajikistan, Tanzania, Thailand, Togo, Tonga, Trinidad & Tobago, Tunisia, Turkey, Turkmenistan, Tuvalu |
| U | Uganda, Ukraine, United Arab Emirates, United Kingdom, United States, Uruguay, Uzbekistan |
| V | Vanuatu, Vatican City, Venezuela, Vietnam |
| Y | Yemen |
| Z | Zambia, Zimbabwe |

</details>

[Read the facts and tips](facts-and-tips.md) or [look up a Help button](README.md#help-buttons).

### Task 3C. Arrays

I will read the countries into `arrCountries: array[1..250] of String` and sort them before adding them to the combo boxes.

| Position | 1 | 2 | 3 | 4 | 5 | … 250 |
| --- | --- | --- | --- | --- | --- | --- |
| arrCountries | Afghanistan | Albania | Algeria | Andorra | Angola | … |

I will use the three parallel arrays declared in `TFactLoader` to keep a fact, its heading and its used flag at the same position.

| Position | 1 | 2 | 3 | 4 | … MaxFacts |
| --- | --- | --- | --- | --- | --- |
| farrFacts | Choosing to… | Opting for… | Investing in… | Educating… | … |
| farrHeadings | Reduce… | Use… | Turn off… | Invest… | … |
| farrUsedFacts | False | False | False | False | … |

### Task 3D. Subroutines

#### Encrypt

I used `function Encrypt(sPW: String): String` in this school project to keep the original password out of sight in the database. The routine is reversible.

```pascal
Result := sPW;
for k := 1 to Length(sPW) do
  Result[k] := Chr(not Ord(sPW[k]));
```

For example, the character code of A is 65. The bitwise complement of 65 as a signed integer is −66. Converting the result to a Delphi character keeps the lower 16 bits, giving ﾾ. Applying the same operation to that character returns A.

#### Help

`procedure Help(sFile: String)` checks whether the file exists. If it is missing, the program displays an error and exits the procedure. Otherwise, it reads one line at a time, inserts a line break between lines and displays the message before closing the file.

```pascal
if not FileExists('Help\'+sFile+'.txt') then
begin
  iBut := MessageDlg('Help file not found! Contact an admin to fix this error.',mtError,[mbAbort],0);
  Exit;
end;

sMessage := '';
AssignFile(FHelp,'Help\'+sFile+'.txt');
Reset(FHelp);
while not EOF(FHelp) do
begin
  ReadLn(FHelp,sLine);
  if sMessage = '' then
    sMessage := sLine
  else
    sMessage := sMessage + #10 + sLine;
end;
iBut := MessageDlg(sMessage,mtInformation,[mbOk],0);
CloseFile(FHelp);
```

## Task 4. Flow diagram and GUI

### Task 4A. Flow diagram

![Navigation between registration, login, the user dashboard and the administrator forms](media/flow.png)

### Task 4B. Graphical user interface

#### frmSignupLogin

I used two panels on the same form, `pnlSignup` and `pnlLogin`.

![Signup form with the example name John Doe and the country set to South Africa](media/signup.png)

The link below **Signup** returns to the login panel. Both panels have a **Did you know?** section.

![Login panel with username, password and a link to register](media/login.png)

#### frmNormalUser

The dashboard is on `tbsWelcome`. Switch to `tbsElectricity` to add a reading.

![The Welcome tab with the user's entries and graph](media/dashboard.png)

![The graph after clicking Expand](media/expanded-graph.png)

![The Tips panel with the user's summary and suggestions](media/tips.png)

![The Electricity tab with a panel for each source](media/electricity.png)

![Adding a generator after clicking Add or](media/add-generator.png)

#### frmAdmin

I used `tbsGenerationMethod` to [view the entries](application-guide.md#view-database) and `tbsGeneration` to [edit the database](application-guide.md#edit-databases).

The Generation Method Viewer displays the electricity entries in a grid. Each row contains the username, entry number, amount emitted, units, emission type, emission value at submission and date submitted.

![Generation Method Viewer showing the electricity entries for three users](media/generation-method-viewer.png)

For example, DefaultUser used 389 units of solar electricity in entry 5. At 0.039 kg of CO₂e per unit, that's 15.171 kg of CO₂e.

| View Database | Calculations and Summaries |
| --- | --- |
| Filter by emission type | Select a calculation, operator and value. |
| Select a date range | Select a country. |
| Select a username | Select a user for a summary. |
| Apply all three filters together or reset the controls | Reset the calculation options. |

![Edit Databases tab for editing emission types and generators and printing the sorted totals](media/edit-databases.png)

## Task 5. Input, processing and output

### Sign-up panel

#### Components and variables

| Component | Use |
| --- | --- |
| `pnlTitle` | Display the program title on all forms. |
| `pnlSignupOne`, `pnlSignupTwo` | Group the input controls. |
| `pnlSignupFact` | Display a random fact. |
| `lblGoLogin` | Return to the login panel. |
| `lblSignupCountries`, `lblSignupDOB`, `lblSignupGender` | Label the combo boxes and date picker. |
| `imgSignupEye` | Show or hide the password. |
| `btnSignup` | Run the sign-up procedure when clicked. |

| Type | Variables in the click procedure |
| --- | --- |
| String | sUsername, sPassword, sPWConfirm, sFirstName, sLastName, sCountry, sContactNo, sEmail, sEmailConfirm, sGender, sLine, sValidError |
| Date | dDOB |
| Integer | iHigh, iLow, iNumber, iSpecial, iDot, iAt, k, iBut |
| Boolean | bValid, bFound, bCheckConfirm, bSpace, bTextFile |
| TextFile | FAdmins |

#### Sign-up input and validation

| Input | Source | Type and format | Component |
| --- | --- | --- | --- |
| sUsername | Keyboard | String, 6 to 20 characters | lbledtSignupUsername |
| sPassword | Keyboard | String, 8 to 30 characters | lbledtSignupPassword |
| sPWConfirm | Keyboard | String, same as password | lbledtSignupPWConfirm |
| sFirstName | Keyboard | String, 2 to 15 characters | lbledtSignupFirstName |
| sLastName | Keyboard | String, 2 to 15 characters | lbledtSignupLastName |
| sCountry | Mouse | String, up to 30 characters | cmbSignupCountries |
| sContactNo | Keyboard | String, exactly 10 digits | lbledtSignupNumber |
| sEmail | Keyboard | String, 6 to 25 characters | lbledtSignupEmail |
| sEmailConfirm | Keyboard | String, same as email | lbledtSignupEmailConfirm |
| dDOB | Mouse or keyboard | Date, yyyy/MM/dd | dtpSignupDOB |
| sGender | Mouse | String, one character | cmbSignupGender |
| sLine | Text file | String, name and surname | Administrator.txt |
| iBut | Mouse | Integer, Yes or No | MessageDlg |

<details>
<summary>Sign-up validation conditions and error messages</summary>

| Condition | Error message |
| --- | --- |
| If sUsername is blank. | Please enter a username. The username field is required to sign up. To avoid this error, make sure you enter a valid username. |
| If sUsername contains a space. | Please remove any spaces from the username. The entered username contains one or more spaces, which are not allowed. To avoid this error, please remove any spaces from the username (also check the last character). |
| If sUsername is shorter than 6 chars. | The username is too short. The entered username is shorter than the characters required. To avoid this error, please enter a username with at least 6 characters. |
| If sUsername is longer than 20 chars. | The username is too long. The entered username is longer than the character limit. To avoid this error, please enter a username with a maximum of 20 characters or fewer. |
| If sPassword is blank. | Please enter a password. A medium or high strength password is required to sign up. To avoid this error, make sure you enter a valid password. |
| If sPassword contains a space. | Please remove any spaces from the password. The entered password contains one or more spaces, which are not allowed. To avoid this error, please remove any spaces from the password (also check the last character). |
| If sPassword is shorter than 8 chars. | The password is too short. The entered password is shorter than the characters required. To avoid this error, please enter a password with at least 8 characters. |
| If sPassword is longer than 30 chars. | The password is too long. The entered password is longer than the character limit. To avoid this error, please enter a password with a maximum of 30 characters or fewer. |
| If sPassword is low strength | The password is of low strength. The entered password can be easily guessed or cracked. To avoid this error, make sure the password is at least of medium strength. Medium strength passwords contain at least 8 characters including 2 lowercase letters, 2 uppercase letters, 1 number and 1 special character. |
| If sPassword and sPWConfirm are not the same. | The password entered in the confirmation field does not match the password in the password field. To avoid this error, please ensure that both password fields contain the same password. Retype the password in the confirmation field to match the original password exactly (The confirmation field will turn green). |
| If sFirstName is blank. | Please enter a first name. The first name field is required to sign up. To avoid this error, make sure you enter a valid first name. |
| If sFirstName contains a space. | Please remove any spaces from the first name. The entered first name contains one or more spaces, which are not allowed. To avoid this error, please remove any spaces from the first name (also check the last character). |
| If sFirstName is shorter than 2 chars. | The first name is too short. The entered first name is shorter than the characters required. To avoid this error, please enter a first name with at least 2 characters. |
| If sFirstName is longer than 15 chars. | The first name is too long. The entered first name is longer than the character limit. To avoid this error, please enter a first name with a maximum of 15 characters or fewer. |
| If sLastName is blank. | Please enter a last name. The last name field is required to sign up. To avoid this error, make sure you enter a valid last name. |
| If sLastName is shorter than 2 chars. | The last name is too short. The entered last name is shorter than the characters required. To avoid this error, please enter a last name with at least 2 characters. |
| If sLastName is longer than 15 chars. | The last name is too long. The entered last name is longer than the character limit. To avoid this error, please enter a last name with a maximum of 15 characters or fewer. |
| If no country is selected | Please select the country you reside in. The country field is required to sign up. To avoid this error, make sure you select a country from the dropdown list. |
| If sContactNo is blank. | Please enter a contact number. The contact number field is required to sign up. To avoid this error, make sure you enter a valid contact number. |
| If sContactNo contains a space. | Please remove any spaces from the contact number. The entered contact number contains one or more spaces, which are not allowed. To avoid this error, please remove any spaces from the contact number. |
| If sContactNo contains characters that are not between 0 to 9. | Please remove any other characters from the contact number. The entered contact number contains characters that aren't numbers from 0 to 9. To avoid this error, please remove other characters from the contact number. |
| If sContactNo is not 10 chars. | The contact number is not the correct length. The entered contact number is not 10 characters in length. To avoid this error, please enter a contact number with 10 characters. |
| If sEmail is blank. | Please enter an email address. The email address field is required to sign up. To avoid this error, make sure you enter a valid email address. |
| If sEmail contains a space. | Please remove any spaces from the email address. The entered email address contains one or more spaces, which are not allowed. To avoid this error, please remove any spaces from the email address (also check the last character). |
| If sEmail is shorter than 6 chars. | The email address is too short. The entered email address is shorter than the characters required. To avoid this error, please enter an email address with at least 6 characters. |
| If sEmail is longer than 25 chars. | The email address is too long. The entered email address is longer than the character limit. To avoid this error, please enter an email address with a maximum of 25 characters or fewer. |
| If sEmail does not have a full stop AND does not have an ‘@’. | The email address requires an '@' symbol and a '.' (full stop). The entered email address does not contain an '@' symbol and does not contain a '.' (full stop). To avoid this error, please enter an email address that contains an '@' symbol and a '.' (full stop). |
| If sEmail does not have a full stop. | The email address requires a '.' (full stop). The entered email address does not contain a '.' (full stop). To avoid this error, please enter an email address that contains a '.' (full stop). |
| If sEmail does not have an ‘@’. | The email address requires an '@' symbol. The entered email address does not contain an '@' symbol. To avoid this error, please enter an email address that contains an '@' symbol. |
| If sEmail and sEmailConfirm are not the same. | The email address entered in the confirmation field does not match the email address in the email address field. To avoid this error, please ensure that both email address fields contain the same email address. Retype the email address in the confirmation field to match the original email address exactly (The confirmation field will turn green). |
| If dDOB is today’s date. | Please select a date of birth from the Date-Time picker that is not today’s date. Your date of birth is required to sign up. To avoid this error, make sure you select a valid date of birth. |
| If dDOB is in the future. | Please select a past date from the Date-Time picker. The date of birth selected currently is a future date. To avoid this error, make sure you select a date of birth that has already passed. |
| If the user is younger than 13. | You must be 13 years or older to use this program. The date of birth selected currently shows that you are [age] years old. If you are under 13, please ask a parent or guardian to complete sign up for you. |
| If no gender is selected | Please select your gender. The gender field is required to sign up. To avoid this error, make sure you select a gender from the dropdown list. |
| If the Administrator.txt file is not found | The Administrator.txt file that is used to load the list of administrators could not be found. Unfortunately, this means you will automatically be a normal user if signup is completed successfully. Contact a developer to fix this error. |

</details>

#### Sign-up processing

I calculate the user's age with `YearsBetween(dDOB, Date)`. If the user's name appears in the administrator file, the answer to the **Yes** or **No** question determines the account type.

![Check the name against the administrator file and record the account type](media/check-admin.png)

![Add the user to tblUsers and create a first entry with zero emissions](media/create-user.png)

![Clear the sign-up controls](media/reset-signup.png)

![Change the password character when the user clicks the eye icon](media/show-password.png)

#### Sign-up output

| Condition | Message | Component and result |
| --- | --- | --- |
| Name found in Administrator.txt | Since your name was found in the Administrator.txt file, you have the option to become an administrator. Choosing this option will always take you to another form with other functions and advanced features. Select Yes if you wish to be an administrator or No if you prefer to be a normal user. | Confirmation dialog. The answer doubles as input. |
| Account created | [FirstName], your account with the username [Username] has been created successfully! Use this username and the password you used when signing up to log in. Welcome to the Carbon Footprint Calculator! | Confirmation dialog with OK. Return to pnlLogin. |

### Login panel

#### Components and variables

The login panel uses `pnlTitle` for the title and `pnlFact` for a random fact. The blue `lblGoSignup` label opens the sign-up panel. Click `imgLoginEye` to show or hide the password and `btnLogin` to log in.

| Type | Variables in the click procedure |
| --- | --- |
| String | sUsername, sPassword, sValidError |
| Integer | iBut, k |
| Boolean | bFound, bValid, bUsernameSpace, bPasswordSpace |

#### Login input and validation

| Input | Source | Type and format | Component |
| --- | --- | --- | --- |
| sUsername | Keyboard | String, 6 to 20 characters | lbledtLoginUsername |
| sPassword | Keyboard | String, 8 to 30 characters | lbledtLoginPassword |

<details>
<summary>Login validation conditions and error messages</summary>

| Condition | Error message |
| --- | --- |
| If sUsername is blank. | Please enter a username. The username field is required to log in. To avoid this error, make sure you enter a valid username. |
| If sUsername contains a space. | Please remove any spaces from the username. The entered username contains one or more spaces, which are not allowed. To avoid this error, please remove any spaces from the username (also check the last character). |
| If sUsername is shorter than 6 chars. | The username is too short. The entered username is shorter than the characters required. To avoid this error, please enter a username with at least 6 characters. |
| If sUsername is longer than 20 chars. | The username is too long. The entered username is longer than the character limit. To avoid this error, please enter a username with a maximum of 20 characters or fewer. |
| If sPassword is blank. | Please enter a password. The password field is required to log in. To avoid this error, make sure you enter a valid password. |
| If sPassword contains a space. | Please remove any spaces from the password. The entered password contains one or more spaces, which are not allowed. To avoid this error, please remove any spaces from the password (also check the last character). |
| If sPassword is shorter than 8 chars. | The password is too short. The entered password is shorter than the characters required. To avoid this error, please enter a password with at least 8 characters. |
| If sPassword is longer than 30 chars. | The password is too long. The entered password is longer than the character limit. To avoid this error, please enter a password with a maximum of 30 characters or fewer. |

</details>

#### Login processing

![Locate the username in tblUsers and check the password](media/check-login.png)

![Open the appropriate form for the user type or report a failed login](media/open-form.png)

#### Login output

| Condition | Message | Component and result |
| --- | --- | --- |
| Successful login | You have logged in successfully! Welcome [FirstName]. | Information dialog with OK. Open frmAdmin or frmNormalUser according to the account type. |

### Admin Edit Databases form

#### Input and validation for btnEmiEdit

| Input | Source | Type | Component | Validation |
| --- | --- | --- | --- | --- |
| rEmm | Keyboard | Real | edtEmiEmitted | Check that the text can be converted to a real number. |

If the conversion fails, display the following message.

> You entered an invalid value for CO₂e emitted. Enter the amount as a number without symbols, spaces or other text.

## Extra information

### Credits

- Mr Long helped me a lot with my PAT. [His Delphi playlist](https://www.youtube.com/playlist?list=PLxAS51iVMjv8Xl1FfV9GQ2dwhqttUrAT6) includes the videos I used.
- [Delphi Basics](https://www.delphibasics.co.uk/) explains the functions and their parameters. I used it to learn how to use `MessageDlg`.
- I used Embarcadero’s article 28325 on password encryption for `Encrypt`. The article is no longer online.
- I used [this country list](https://gist.github.com/kalinchernev/486393efcca01623b18d) for `Countries.txt`.

### Delphi plugins and external tools

I didn't use any third-party Delphi plugins or external Delphi tools.

### Program documentation

I wrote the [application guide](application-guide.md) for normal users. Most of the instructions are also available through the program's **Help** buttons.

## Declaration of authenticity

Grade 12 IT Practical Assessment Task, 18 August 2023

> I hereby declare that the contents of this assessment task are my own original work (except where there is clear acknowledgement and appropriate reference to the work of others) and have not been plagiarised, copied from someone else or previously submitted for assessment by anyone.
