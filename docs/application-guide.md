# Carbon Footprint Calculator

Johan Nel, Hoërskool Secunda | [Application documentation for normal users (PDF)](../IT%20PAT%202023%20Application%20Documentation.pdf)

- [Frequently asked questions](#frequently-asked-questions)
- [Signing up](#signing-up)
- [Logging in](#logging-in)
- [User dashboard](#user-dashboard)
- [Calculating your carbon footprint](#calculating-your-carbon-footprint)
- [What is the generation method?](#what-is-the-generation-method)
- [What is the date of submission?](#what-is-the-date-of-submission)
- [Administrator help](#administrator-help)

To try the program without signing up, log in as `DefaultUser` with the password `CarbonPAT!23`. You can also [try the other sample accounts](../README.md#sample-accounts).

## Frequently asked questions

- [Signing up](#signup-faqs) · Choosing a username, changing your details and forgotten passwords
- [Logging in](#login-faqs) · Resetting your password and changing your username
- [User dashboard](#dashboard-faqs) · Editing entries and deciding how often to submit them
- [Electricity](#electricity-faqs) · Using today's date, adding generators and correcting calculations
- [Generation method](#generation-method-faqs) · Missing sources and changing the method
- [Date of submission](#date-of-submission-faqs) · Changing the date and its effect on earlier calculations

## Signing up

[In-app help](../Help/Signup.txt)

### Instructions

Select **Click here to Sign up** on the Login form.

![Signup form with the example name John Doe](media/signup.png)

1. Choose a username that nobody else has used. You’ll use it to log in. It must be 6 to 20 characters long, without spaces.
2. Enter a password of medium or high strength. Use 8 to 30 characters without spaces, including at least two lowercase letters, two uppercase letters, one number and one special character. Retype it in the confirmation box. The box turns green when the passwords match.
3. Enter your first name and surname, each 2 to 15 characters long. Leave out spaces in the first name.
4. Check the country selected for you and change it if necessary.
5. Enter your 10-digit contact number without spaces.
6. Enter your email address (6 to 25 characters, without spaces), including the `@` and the full stop. Type it again in the confirmation box. As with your password, the box turns green when the two match.
7. Select your date of birth from the calendar. Choose a date in the past. You must be at least 13 to sign up. If you're younger, ask an adult to sign up for you.
8. Select your gender from the dropdown list.
9. Click **Signup**.

### Other buttons

- **Click here to Login** takes you back to the Login form if you already have an account.
- **Reset** clears all the fields on the Signup form.

### Signup FAQs

**Can I change my username later?**

No. Once you’ve signed up, you’ll use the same username each time you log in.

**What if I forget my password?**

Contact an administrator. You can’t reset your own password on the Signup form.

<a id="can-i-edit-my-details-later"></a>

**Can I edit my personal information later?**

You can’t update your personal information yourself after signing up. Contact an administrator if you need to correct it.

## Logging in

[In-app help](../Help/Login.txt)

![Login form with the username and password fields](media/login.png)

### Login instructions

1. Enter your username and password in the two boxes.
2. Click **Login**. The program checks your details and opens the dashboard for a normal user or the [administrator screen](#administrator-help) for an administrator.

### Other login buttons

- Click the blue **Click here to Sign up** text to create an account.
- **Reset** clears both your username and password.

### Login FAQs

**What if I forget my password? Can I change my password?**

Contact an administrator to reset it. The **Reset** button only clears the fields on the form. It doesn’t change your password.

**Can I change my username?**

No. Use the username you chose when you signed up.

## User dashboard

[In-app help](../Help/Welcome.txt)

![The dashboard with the entry history and carbon footprint graph](media/dashboard.png)

| On the dashboard | What it shows |
| --- | --- |
| Carbon Footprint | The sum of all the entries you've submitted. |
| Your Status | How your total compares with other users' totals. The square ranges from dark green (very low) to dark red (very high). Click it to refresh the dashboard. |
| Average Carbon Footprint | The average for users whose total is above zero. |
| Carbon Footprint Entries | Your entries in date order, starting with the oldest. Each line shows the entry number, submission date, CO₂e emitted, emission type and running total. |

The **Individual** line on the graph shows how much each entry added. The **Total** line shows your running total. Right-click and drag to move around the graph or click **Expand 📊** for a larger view. Click **Shrink 📊** to return to the dashboard.

Click **Tips** to see a summary of your entries and suggestions based on your status.

For example, `DefaultUser` starts with 51.98 kg of CO₂e. Submit 100 units of solar electricity at 0.039 kg per unit. The green line should show 3.90 kg for that entry and the red line should reach 55.88 kg.

[Read the facts and tips for each category](facts-and-tips.md)

### Dashboard FAQs

**Can I edit or delete my entries?**

No. Once you’ve submitted an entry, you can’t edit or delete it.

<a id="how-often-should-i-submit-an-entry"></a>

**How often should I update my carbon footprint entries?**

Try to cover the same period each time. For example, if you enter a week's electricity usage every Sunday, you can compare one week with the next on the Individual line.

## Calculating your carbon footprint

[In-app help](../Help/Electricity.txt)

Open **Electricity**. There are two panels, one for electricity from the grid and one for electricity from a generator.

![Electricity calculations for the main grid and a generator](media/electricity.png)

### Panel 1. Main Grid Electricity

1. Enter the number of units you used. One unit is 1 kWh. If you have the amount you paid instead, click **or Calculate** and enter the amount without the currency symbol. For example, for R700.99, enter `700.99`.
2. Choose the [generation method](#what-is-the-generation-method) from the list.
3. Check the [date of submission](#what-is-the-date-of-submission). The program uses today's date unless you change it.
4. Click **Calculate** to see the emissions for those units.

### Panel 2. Other Electricity Source

1. Select your generator. Check its details under **Chosen Generator Info**. If yours isn't listed, [add it](#adding-a-generator).
2. Enter the litres of fuel you used. If you know how long the generator ran instead, click **or Calculate** and enter the time in minutes.
3. Check the [date of submission](#what-is-the-date-of-submission). You can leave it on today's date.
4. Click **Calculate** to see the emissions for the fuel you used.

### Adding a generator

You only need to add a generator if you want to use one that is missing from the list.

![Adding a generator on the Electricity screen](media/add-generator.png)

1. Click **Add or** on the second panel.
2. Enter the name and brand, select the fuel type and enter the capacity in kW or kVA. Enter the kilograms of CO₂e emitted per litre of fuel.
3. Click **Add**. When you return to the second panel, the new generator will already be selected. Other users can now select it too.

### Saving your calculation

Check the result, source and date before clicking **Submit** on the panel you used. **You can't edit or delete a submitted entry.** To start over before submitting, click **Reset**. It clears only the panel you're working on.

### Electricity FAQs

**Can I calculate my carbon footprint without changing the date?**

Yes. The program uses today’s date by default. Click the **?** next to the date field for more information.

**Is adding a generator mandatory for the calculation?**

No. You only need to add a generator if you used one that isn’t already on the list. For electricity from the grid, use the first panel.

**Can I edit/delete my submitted calculation later?**

No. Check the result before you click **Submit**. Once you’ve submitted it, **Reset** won’t undo the entry.

## What is the generation method?

[In-app help](../Help/GenerationMethod.txt)

It’s how the electricity you used was produced. Each method has an emission factor, measured in kilograms of CO₂e (carbon dioxide equivalent) per kWh. The same number of units can therefore give you a different result if you change the source.

### Choosing the right generation method

1. Open the list of generation methods on the **Main Grid Electricity** panel.
2. Select the source that most closely matches the electricity you used.
3. Look below the list to see how much CO₂e that source emits per unit of electricity.

### Generation method FAQs

**What if my electricity source doesn't fit any available generation method?**

Choose the closest option, or ask an administrator to [add the missing generation method](#add-or-edit-an-emission-type).

**Can I change the generation method later?**

You can change it before you click **Submit**. Once you’ve submitted the calculation, you can’t change its generation method.

## What is the date of submission?

[In-app help](../Help/DateOfSubmission.txt)

It’s the date the program uses to place the entry in your history. Leave it on today’s date if you’re submitting today’s reading. If you forgot to enter Sunday’s reading, for example, you can still record it against Sunday.

### Instructions for changing the date

1. Click the **Date of Submission** field on the panel you’re using.
2. The calendar will open. Select the date you want to use.
3. Check the date before you submit. Only choose a past or future date if that’s where the reading belongs in your history.

### Date of submission FAQs

**Can I change the Date of Submission later?**

No. Once you’ve clicked **Submit**, you can’t change the date of that calculation.

**Will the Date of Submission affect my previous calculations?**

Yes. The program lists entries in date order. If you add Sunday’s reading on Wednesday but select Sunday as the date, the running total changes from Sunday onwards. The amounts calculated for the other entries stay the same.

## Administrator help

The [PDF](../IT%20PAT%202023%20Application%20Documentation.pdf) covers the normal user’s screens. These two sections cover the View and Edit instructions in the program. Log in as `DemoAdmin` with the password `CarbonPAT!23` to try them.

### View Database

[In-app help](../Help/View.txt)

The **Generation Method Viewer** opens with the entries in `tblElectricity`, sorted by username and then by date.

![Generation Method Viewer with sample electricity readings](media/generation-method-viewer.png)

#### Filtering the entries

Click **Display** next to the filter you want to use.

| Filter | What to select |
| --- | --- |
| Emission Type | The source you want to see, for example solar electricity. |
| Date Between | The first and last dates to include. Both dates count. |
| Username | The user whose entries you want to see. |

**Display All** applies all three filters together. For example, select solar electricity, 1 July to 31 August 2023 and `DefaultUser` to see that user’s solar readings for those two months. **Reset** clears the selections on that panel and sets the dates back to today.

#### Calculations and summaries

- **Calculate Info**. Choose `MIN`, `MAX`, `SUM` or `AVG`, an operator and a number. For example, choose `SUM`, `>` and `50`, then click **Display** to see users whose total exceeds 50 kg of CO₂e.
- **Country**. Select a country and click **Display** to see entries for users from that country.
- **User Summary**. Select a username and click **Display** to see the sum, average, minimum and maximum emissions for that user.

The calculations and user summary exclude entries with zero emissions. **Reset** clears the controls on this panel.

### Edit Databases

[In-app help](../Help/Edit.txt)

![Edit Databases with the generator, emission type and printing controls](media/edit-databases.png)

#### Add or edit an emission type

To change an existing value, select the emission type. The current CO₂e value will appear in the text box. Enter the new value and click **Edit**.

To add a generation method, enter a name of 3 to 48 characters without spaces. Leave out the `E ` or `G ` prefix. The program adds `E ` for you. Enter the CO₂e emitted per unit and click **Add**.

#### Edit or delete a generator

1. Select the generator from the list. The program fills in its details.
2. Change the details and click **Edit**. The `EmissionType` stays the same, so the name in the list may still show the old details.
3. If you want to remove a generator instead, select it, click **Delete** and confirm. This removes it from `tblGenerator`. Its emission type and previous electricity entries stay in `tblEmission` and `tblElectricity`.

**Reset** clears the fields on the panel you’re working on.

#### Print carbon footprints

The **Rich Edit** box already contains the users’ carbon footprint information. Click **Update** to refresh it. Click **Print** and confirm to send what’s currently in the box to the default printer.
