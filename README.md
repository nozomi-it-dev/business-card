# Nozomi Business Card

A web app for creating and managing digital business cards for Nozomi Enterprise (Thailand) Co., Ltd., with an admin editor, a card storage page, and a public QR link that downloads the card for clients.

## Features

- **Authorization**: Cookie-based master password. The lock icon in the header unlocks create, update, and delete privileges for 7 days.
- **Card Creation**: Form with a real-time card preview. Validates phone number (10 digits) and email format; the CREATE button appears only when all fields are valid.
- **Card Storage**: Searchable list of all cards with initials avatars. Authorized users can select and batch-delete multiple cards.
- **Card View**: Landscape-optimized view with the full-size card on the left and the QR code and card selector on the right.
- **Public View** (`/view/:id`): Auto-downloads the business card image when a client opens the link from a QR scan.
- **Image Download**: Generates a high-resolution PNG via canvas rendering, named `Nozomi Business Card - [Name] ([Position]).png`.
- **Responsive**: Portrait and landscape layouts are handled separately via CSS media queries.

## Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/nozomi-it-dev/business-card.git
   ```

2. **Prerequisites**
   - Node.js 18+
   - A Firebase project

3. **Set Up**
   ```bash
   npm install
   cp .env.example .env
   ```
   Fill in `.env`:

   | Variable | Description |
   | --- | --- |
   | `VITE_FIREBASE_*` | Firebase project configuration |
   | `VITE_MASTER_PASSWORD` | Password required to create, update, and delete cards |

4. **Run**
   ```bash
   npm run dev
   ```

## Usage

1. **Authorize**: Tap the lock icon (top right) and enter the master password.
2. **Create a card**: Go to the New Card tab, fill in all fields, and tap CREATE.
3. **Edit a card**: Tap any card in Storage to open it in the editor, make changes, and tap UPDATE.
4. **Delete cards**: In Storage, tap Edit, select one or more cards, and tap Delete.
5. **View / Download**: Tap a card in edit mode to open the card view. The QR code links clients directly to the auto-download page.

## License

© 2025 Nozomi Enterprise (Thailand) Co., Ltd. All rights reserved.
