# Getting Started

## First run on a server

1. Start the server or the container. Its log shows a line with the **setup token**
   (`docker logs usagepossible` for the container).
2. Open `https://<server>:8443` and accept the certificate the server made for itself.
3. Enter the setup token, then choose the user name and password of the first admin.
4. The welcome page opens. Select **Start**.

Add the other people who use it, as admins or viewers, in **Setup › Users**. See
[Users and Sign-in](Users-and-Sign-in).

## First run on the desktop

Open UsagePossible from the Start menu or your desktop's app list. There is no sign-in: the app is
yours as the user signed in to the computer. The welcome page opens; select **Start**.

## Finding your way around

The navigation on the left has four groups:

- **Monitor**: what was collected and what needs a look: the **Dashboard**, **Alerts**, **Spend**,
  **Metrics** and **Reports**.
- **Rules**: what usage and spend are measured against: **Budgets** and **Policies**.
- **Agent**: changes the agent proposes for you to approve (**Proposals**), what it knows about
  each provider (**Research**), and your chats with it (**Chats**).
- **Setup**: **Providers**, **Accounts**, **Channels**, **Users** (server only), **Settings** and
  the **Audit log** of who changed what.

Viewers see the same groups with only the pages they can use. The foot of the navigation shows the
version and when it was built.

The title bar has the **?** button, which opens this guide, and **About**, with the version, the
check for updates and support. A server also shows who is signed in, which opens your profile, and **Sign out**.
