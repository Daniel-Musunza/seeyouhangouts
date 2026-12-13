# Skill: See You Hangouts – Interactive HTML UI Prototype

## 1. Objective

Build a modern, responsive, interactive HTML mockup for **See You Hangouts**, a social events, hangouts and travel platform.

**Brand slogan:** See You on the Next One.

The prototype should demonstrate the complete user experience, from discovering hangouts and registering to organizing events, managing bookings, requesting payouts and administering the platform.

This is a frontend-only prototype. Use mock data and browser local state. No real backend, payment processing or authentication integration is required.

## 2. Technology Requirements

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts
- Lucide icons
- Responsive design (mobile, tablet and desktop)
- Local mock data for users, hangouts, bookings and transactions.

Build a clean, reusable component structure. If possible, organize the project into separate HTML, CSS and JavaScript files.

## 3. Brand Identity

### Brand name
**See You Hangouts**

### Typography
- Headings: Sora (700)
- Body: Plus Jakarta Sans (400, 500, 600, 700)
- Buttons: Plus Jakarta Sans (600)

### Official colour palette

| Colour | Hex | Usage |
|---|---|---|
| Tropical Blue | #4DCBDF | Primary colour and all buttons |
| Adventure Red | #DC120A | Secondary accent and highlights |
| Warm White | #E7E4E1 | Main page background |
| Sky Grey | #B4CAD3 | Borders and subtle backgrounds |
| Black | #000000 | Most text |
| White | #FFFFFF | Cards and surfaces |

### Design rules
- Tropical Blue must be the default background for all buttons.
- Button text should be black.
- Use Adventure Red sparingly for important highlights and alerts.
- Do not use gold or deep black.
- Prefer white cards against Warm White backgrounds.
- Use rounded cards, subtle shadows and generous spacing.
- Keep the interface minimal, modern, youthful and premium.
- Avoid excessive gradients and unnecessary decorations.
- Use attractive real-world travel and social photography.

## 4. Application Structure

The application has three main sections:

1. Public website.
2. User application dashboard.
3. Admin application dashboard.

The user dashboard should be accessible after clicking Login using a mock authentication flow.

Include a role switcher inside the dashboard that allows switching between User and Admin modes for demonstration purposes.

Switching to Admin must provide all normal user features PLUS administrative features.

## 5. Public Pages

### A. Landing Page

Create an attractive landing page with:

**Header**
- See You Hangouts logo/name.
- Home
- Hangouts
- About
- How It Works
- Contact
- Login
- Register

About, How It Works and Contact should appear as navigation links, but clicking them should not navigate or perform any action in this prototype.

Home and Hangouts should work.

**Hero section**
- Headline: "Life is better together."
- Supporting text: "Discover hangouts, meet new people and create unforgettable memories."
- Primary CTA: Explore Hangouts.
- Secondary CTA: Create an Account.
- Large lifestyle/travel background image or photography.

**Featured Hangouts**
- Display featured monthly hangouts.
- Large attractive event cards.
- View All button.

**Explore Categories**
Examples:
- Beach Hangouts
- Adventure Trips
- Food & Dining
- Road Trips
- Parties & Nightlife
- International Trips
- Camping
- Weekend Getaways

**How It Works**
1. Discover experiences.
2. Book your spot.
3. Meet new people.
4. Make memories.

**Community section**
Promote the idea of organizing your own hangout and meeting people with similar interests.

**Footer**
- Brand name and slogan.
- Social media links (visual only).
- Public navigation links.
- Copyright.

### B. Hangouts Listing Page

Display all published hangouts in a searchable and filterable listing.

Include:
- Search by hangout title or destination.
- Category filters.
- Location filter.
- Date filter.
- Price filter.
- Upcoming hangouts.
- Featured hangouts.
- Pagination or Load More.

Each hangout card should display:
- Cover image.
- Hangout title.
- Category.
- Date.
- Location.
- Starting price.
- Number of available spots.
- Organizer.
- View Hangout button.

### C. Hangout Details Page

When a user clicks a hangout card, open a detailed event page.

Include:

**Overview**
- Cover image/gallery.
- Title.
- Description.
- Category.
- Organizer profile.
- Organizer verification badge.

**Event information**
- Date.
- Starting and ending time.
- Venue.
- Meeting point.
- Google Maps link (visual only).

**Activities**
- List of planned activities.

**Pricing**
- Booking fee.
- What's included.
- What's excluded.
- Payment options.

**Participants**
- Current participant count.
- Minimum participants required.
- Maximum participants.
- Available slots.

**Booking**
- Express interest.
- Book a slot.
- Pay full amount or deposit (mock interaction).

**Additional information**
- What to bring.
- Dress code.
- Requirements.
- Cancellation policy.
- Trip itinerary where applicable.

## 6. Authentication Pages

### Registration

Fields:
- Full name.
- Email.
- Phone number.
- Password.
- Confirm password.

Include a Register button and link to Login.

### Login

Fields:
- Email.
- Password.
- Login button.
- Register link.

Use mock authentication.

After clicking Login, redirect directly to the User Dashboard.

For the prototype, provide demo credentials or allow any valid-looking credentials.

## 7. User Dashboard

Create a modern dashboard with a sidebar on desktop and responsive navigation on mobile.

### Dashboard navigation

- Overview
- Explore Hangouts
- My Bookings
- My Hangouts
- Create Hangout
- Saved Hangouts
- Notifications
- Wallet & Transactions
- Profile
- Settings

### Overview

Display:
- Welcome message.
- Upcoming bookings.
- My organized hangouts.
- Total hangouts attended.
- Total hangouts organized.
- Wallet balance.
- Recent activity.

### Explore Hangouts

Show the public hangout listing within the dashboard.

Users should be able to discover, book and express interest in events.

### My Bookings

Display:
- Hangout name.
- Event date.
- Booking status.
- Payment status.
- Amount paid.
- View details button.
- Cancellation option (mock).

### My Hangouts

Display hangouts created by the logged-in user.

Include:
- Draft.
- Published.
- Fully booked.
- Completed.
- Cancelled.

Each hangout should have a Manage button.

### Create Hangout

Create a multi-section form.

**Basic Information**
- Title.
- Short description.
- Detailed description.
- Category.
- Cover image.
- Activities.

**Date and Location**
- Hangout date.
- Start time.
- End time.
- Location.
- Meeting point.

**Booking and Pricing**
- Booking fee.
- Payment options.
- Minimum participants.
- Maximum participants.
- Booking deadline.
- Refund policy.

**What's Included**
- What's included in the fee.
- What's excluded.
- What participants should bring.
- Dress code.

**Logistics**
- Transport arrangements.
- Accommodation.
- Meals.
- Itinerary.

Include Save as Draft and Publish Hangout buttons.

### Manage Hangout

When an organizer opens their hangout, display:

- Event overview.
- Booked participants.
- Participant contact details (mock).
- Payment records.
- Participant count versus minimum requirement.
- Participant count versus maximum capacity.
- Event status.
- Edit hangout.
- Cancel hangout.

Include a participant management table.

## 8. Organizer Payout System

This is an important feature.

Organizers need access to collected money to prepare and facilitate their events.

The prototype must demonstrate the following model:

- The platform collects participant payments.
- The platform retains a 10% commission.
- The organizer receives the remaining 90%, less any applicable payment processing fees.
- Organizers can use collected funds for event preparations.

### Payout eligibility

Each hangout has a minimum participant requirement.

The organizer can request a payout only when the number of confirmed paid participants reaches or exceeds the minimum participants required.

Example:

- Hangout: Diani Beach Escape.
- Minimum participants: 10.
- Confirmed paid participants: 12.
- Booking fee: KES 2,500.
- Total collected: KES 30,000.
- Platform commission (10%): KES 3,000.
- Organizer's available share: KES 27,000 before other applicable fees.

When the minimum is not achieved:
- Display a message explaining that the minimum participant requirement has not been reached.
- Disable the Request Payout button.

When the minimum is achieved:
- Display an eligible payout status.
- Enable the Request Payout button.
- Allow the organizer to enter or select a payout amount.
- Allow the organizer to select a payout method.
- Display a confirmation modal.

### Payout status

Include:
- Not Eligible.
- Eligible.
- Requested.
- Processing.
- Paid.
- Rejected.

### Wallet

Display:
- Total collected.
- Platform commission.
- Available organizer balance.
- Total withdrawn.
- Pending payouts.
- Transaction history.

Payout requests should appear in the admin dashboard for review.

For this mockup, simulate payout requests and their status changes without transferring actual money.

## 9. Event Completion Confirmation

On the scheduled hangout date, simulate sending notifications to booked participants.

Ask:

"Did this hangout happen as advertised?"

Options:
- Yes, the hangout happened.
- It happened, but not as advertised.
- No, the hangout did not happen.

Allow optional comments.

Display collected confirmations and complaints in the organizer's event management page and admin dashboard.

Include participant ratings and reviews after completion.

## 10. Admin Dashboard

The Admin Dashboard must contain ALL user dashboard functionality PLUS administrative management features.

Add a prominent role switcher in the dashboard header:

**Viewing as: User | Admin**

Switching to User should display the normal user experience.

Switching to Admin should display the complete administrative interface.

This is for prototype demonstration only. It should not represent a real security permission system.

### Admin navigation

**Overview**
- Total users.
- Total organizers.
- Total published hangouts.
- Total bookings.
- Total revenue collected.
- Platform commission.
- Pending payout requests.
- Reported events.

**User Management**
- List all users.
- Search users.
- View user profiles.
- View booking history.
- View organized hangouts.
- Verify organizers.
- Suspend or activate accounts.

**Hangout Management**
- View all hangouts.
- Approve or reject hangouts.
- Feature or unfeature hangouts.
- Edit or remove hangouts.
- View participants.
- Monitor event status.

**Booking Management**
- View all bookings.
- View payment records.
- Monitor booking statuses.
- View cancellation requests.

**Payout Management**
- View all payout requests.
- View organizer details.
- View hangout details.
- View requested amounts.
- Approve or reject payout requests.
- Mark payouts as paid.
- View payout history.

**Reports and Disputes**
- View participant complaints.
- View event confirmation results.
- Investigate reported hangouts.
- Review organizer history.
- Suspend suspicious organizers.

**Platform Management**
- Manage categories.
- Manage featured hangouts.
- Manage homepage content.
- Manage platform settings.
- View transactions and revenue reports.

### Important Admin Rule

An administrator should be able to perform normal user actions, including:
- Create hangouts.
- Book hangouts.
- Express interest.
- Manage personal bookings.
- Manage their own events.
- Request eligible payouts.

Admin functionality must be additional functionality, not a separate restricted application.

## 11. Notifications

Create a notification interface with sample notifications for:

- Booking confirmation.
- New booking received.
- Payment received.
- Minimum participants reached.
- Payout eligibility.
- Payout request updates.
- Upcoming hangout reminders.
- Event-day confirmation requests.
- Event cancellation.
- New reviews.
- Admin announcements.

## 12. Sample Data

Populate the prototype with realistic sample content.

Suggested hangouts:

1. Diani Beach Escape – KES 2,500.
2. Nairobi Rooftop Dinner – KES 3,000.
3. Watamu Weekend Getaway – KES 8,500.
4. Mombasa Adventure Day – KES 1,500.
5. Dubai Group Experience – KES 85,000.
6. Naivasha Camping Weekend – KES 5,000.

Include different categories, dates, organizers, participant counts and booking statuses.

Create sample users with different roles and verification statuses.

Include sample bookings, wallet transactions, payout requests and event reports.

## 13. Interactive Requirements

The prototype must be genuinely interactive, not just static HTML screens.

Implement:

- Navigation between public pages.
- Register and Login flows.
- Dashboard access after Login.
- User/Admin role switcher.
- Create and publish hangouts.
- Search and filter hangouts.
- Open hangout details.
- Express interest.
- Simulate bookings and payments.
- View bookings.
- Manage created hangouts.
- Participant count updates.
- Automatic payout eligibility based on minimum participants.
- Payout request submission.
- Admin payout approval and rejection.
- Event completion confirmations.
- Notification updates.
- Profile editing.
- Responsive mobile navigation.
- Modal dialogs and confirmation messages.

Use localStorage to preserve prototype data and state across page refreshes where practical.

All mock interactions should give visible feedback.

## 14. Design Quality Requirements

The result should look like a production-ready SaaS and lifestyle platform, not a basic school project.

Prioritize:
- Strong visual hierarchy.
- Beautiful photography.
- Clean spacing.
- Consistent typography.
- Consistent card design.
- Responsive layouts.
- Clear navigation.
- Modern dashboard tables.
- Attractive empty states.
- Good loading and success states.
- Accessible forms and buttons.

Avoid:
- Excessive colours.
- Too many borders.
- Overcrowded dashboards.
- Generic template appearance.
- Unnecessary animations.
- Inconsistent spacing.
- Placeholder text everywhere.

## 15. Final Deliverable

Generate a complete working HTML prototype that can be opened in a browser.

The prototype must include:

1. Public landing page.
2. Hangouts listing.
3. Hangout details.
4. Login page.
5. Registration page.
6. User dashboard.
7. Create/manage hangout interface.
8. Organizer wallet and payout interface.
9. Admin dashboard.
10. User management.
11. Hangout management.
12. Booking management.
13. Payout management.
14. Reports and notifications.

The public experience, user dashboard and admin dashboard must all share the same branding and design system.

**Final product identity:**

See You Hangouts

*See You on the Next One.*

Build the prototype as one coherent application, with realistic navigation and connected mock interactions.