https://firebase.google.com/docs/auth/web/email-link-auth?authuser=0

## 1. Registration Flow
User goes to landing page (e.g. /register)
1. Completes registration form, form calls Firebase Cloud Function
2. Function validates form data, creates TEMPORARY registration record (e.g. `db/registrations/{id}` w/ unverified flag), and sends magic link via Twilio (email sending service we'll set up - also used for sms)
3. User verifies email w/ magic link, redirected to landing page confirmation screen
4. Complete authentication flow in frontend
5. Backend cloud function detects new user account created and gives them account claim `role: participant`

## 2. Checkin Flow
1. Organizer goes to checkin panel on dashboard which lists all registrations
2. Organizer selects participant, dashboard asks to tap card
3. Organizer taps card and completes checkin
4. Backend provisions `db/users/{id}` for event related data and assigns card ID to participant

## 3. Dashboard Flow
1. Participant tries logging into dashboard. Backend sends magic link
2. Fails if no data in `db/users/{id}` (i.e. not checked in)
3. If data exists, user is logged in

Special cases
- organizers' emails will be hardcoded in backend. if organizer logs in, backend will create user account for them with claim `role: organizer`
- im thinking we manually add 'users' for judges and mentors. perhaps thru organizer view of dashboard.