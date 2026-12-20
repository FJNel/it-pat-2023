# Carbon Footprint Calculator

Johan Nel, Hoërskool Secunda | [Application documentation for normal users (PDF)](../IT%20PAT%202023%20Application%20Documentation.pdf)

- [Signing up](#signing-up)
- [Logging in](#logging-in)
- [User dashboard](#user-dashboard)
- [Calculating your carbon footprint](#calculating-your-carbon-footprint)
- [What is the generation method?](#what-is-the-generation-method)
- [What is the date of submission?](#what-is-the-date-of-submission)

To try the program without signing up, log in as `DefaultUser` with the password `CarbonPAT!23`. You can also [try the other sample accounts](../README.md#sample-accounts).

## Signing up

Select **Click here to Sign up** on the Login form.

![Signup form with the example name John Doe](media/signup.png)

1. Choose a username that nobody else has used. It must be 6 to 20 characters long, without spaces.
2. Enter a password of medium or high strength. Use 8 to 30 characters without spaces, including at least two lowercase letters, two uppercase letters, one number and one special character. Retype it in the confirmation box. The box turns green when the passwords match.
3. Enter your first name and surname, each 2 to 15 characters long. Leave out spaces in the first name.
4. Check the country selected for you and change it if necessary.
5. Enter your 10-digit contact number without spaces.
6. Enter your email address (6 to 25 characters, without spaces), including the `@` and the full stop. Type it again in the confirmation box. As with your password, the box turns green when the two match.
7. Select your date of birth. You must be at least 13 to sign up. If you're younger, ask a parent or guardian for help.
8. Select your gender.
9. Click **Signup**.

Already have an account? Select **Click here to Login** to go back. **Reset** clears all the fields on the form.

### Can I edit my details later?

You can't change your username after signing up. Contact an administrator if you need to correct your personal information or reset your password.

## Logging in

Enter your username and password and click **Login**. If you make a mistake, you can use **Reset** to clear both fields. The blue sign-up link takes you back to the registration form.

## User dashboard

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

### How often should I submit an entry?

Try to cover the same period each time. For example, if you enter a week's electricity usage every Sunday, you can compare one week with the next on the Individual line.

## Calculating your carbon footprint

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
3. Check the date of submission.
4. Click **Calculate** to see the emissions for the fuel you used.

### Adding a generator

You only need to add a generator if you want to use one that is missing from the list.

![Adding a generator on the Electricity screen](media/add-generator.png)

1. Click **Add or** on the second panel.
2. Enter the name and brand, select the fuel type and enter the capacity in kW or kVA. Enter the kilograms of CO₂e emitted per litre of fuel.
3. Click **Add**. When you return to the second panel, the new generator will already be selected. Other users can now select it too.

### Saving your calculation

Check the result, source and date before clicking **Submit** on the panel you used. **You can't edit or delete a submitted entry.** To start over before submitting, click **Reset**. It clears only the panel you're working on.

## What is the generation method?

It's how the electricity you used was produced. The figure below the list tells you how much CO₂e (carbon dioxide equivalent) the selected source emits per kWh. The same number of units can therefore give you a different result if you change the source.

Choose the closest match. If the source you use is missing, ask an administrator to add it. You can't change the method for an entry once you've submitted it.

## What is the date of submission?

It's the date the program uses to place the entry in your history. Normally you can leave it on today's date. If you forgot to enter Sunday's reading, for instance, click the date field and pick Sunday on the calendar.

You can select a past, present or future date. That choice affects where the entry appears in the list and when it changes your running total. You can't change the date after submitting. Click the **?** next to the field to see the instructions again.
