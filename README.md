# UniMarket — Campus Marketplace & Rental Platform

A peer-to-peer campus marketplace for students and faculty of Noakhali Science and Technology University (NSTU). Users can buy, sell, rent, and exchange textbooks, electronics, dorm essentials, and everyday items within the university community.

Group project developed at the Institute of Information Technology (IIT), NSTU.

- **Repository:** https://github.com/shorna66/UniMarket
- **Original Team Repository:** https://github.com/AyorafHossain/UniMarket_SPL2_Project

## Overview

The platform consists of two Flutter applications:

- **`uni_market` (Student / Seller App — Android, iOS, Web):** Supports item browsing, product listing, real-time messaging, order management, rental and item-exchange requests, support tickets, and SSLCommerz payments.
- **`uni_market_admin` (Admin Console):** Provides an analytics dashboard, category management, listing moderation, payout approval, user management, and support ticket handling.

## Key Features

- **Multi-Mode Trading:** Buy, sell, rent, and exchange items within the campus community.
- **Real-Time Communication:** One-to-one chat supporting text, image, video, and audio sharing.
- **Push Notifications:** Instant alerts powered by Firebase Cloud Messaging (FCM).
- **Order & Request Tracking:** End-to-end management for purchases, rentals, and exchange proposals.
- **User Engagement & Support:** Product reviews, wishlist, and an integrated support ticket system.
- **Payment Gateway:** SSLCommerz V4 integration (sandbox mode) via WebView checkout.
- **Campus Access Control:** NSTU student email gating for sign-up alongside Google Sign-In.
- **Admin Moderation:** Ban/unban users, approve seller payouts, moderate listings, and manage categories.

## Tech Stack

| Area | Technology |
| :--- | :--- |
| **Framework** | Flutter, Dart |
| **State Management** | Provider (`ChangeNotifier`, `ChangeNotifierProxyProvider`) |
| **Authentication** | Firebase Authentication (Email/Password, Google Sign-In) |
| **Database** | Cloud Firestore (with security rules) |
| **Notifications** | Firebase Cloud Messaging (FCM) |
| **Media Storage** | Cloudinary (unsigned uploads) |
| **Payments** | SSLCommerz V4 (WebView checkout) |
| **Charts & Analytics** | `fl_chart` |

## Architecture

Both applications follow a clean, four-layer architecture:

1. **Presentation:** UI screens and reusable widgets.
2. **State:** Provider classes (`Auth`, `Cart`, `User`, `Navigation`).
3. **Services:** Business logic and API wrappers (`Auth`, `Product`, `Order`, `Chat`, `Cloudinary`, `Payment`).
4. **Cloud APIs:** Firestore, Firebase Auth, Cloudinary, SSLCommerz.

There is no custom application server. Access control is enforced through Firestore security rules and client-side service classes.

## Repository Structure

```text
UniMarket/
├── uni_market/          # Student / seller app
│   ├── lib/
│   │   ├── config/      # Payment gateway configuration
│   │   ├── constants/   # Colors, routes, constants
│   │   ├── models/      # Order, Product, User, etc.
│   │   ├── providers/   # State management
│   │   ├── screens/     # auth, chat, checkout, exchange, home, orders,
│   │   │                # product details, profile, sell, seller, support, wishlist
│   │   ├── services/    # Firestore, Auth, Cloudinary, Payment
│   │   ├── utils/
│   │   └── widgets/
│   ├── firestore.rules
│   └── pubspec.yaml
└── uni_market_admin/    # Admin console
    └── lib/
        ├── screens/     # dashboard, categories, orders, payouts,
        │                # products, support tickets, users
        └── services/
```

## Getting Started

### Prerequisites

- Flutter SDK 3.24 or higher
- JDK 17
- Android Studio or VS Code with the Flutter extension

### Run the Apps

```bash
git clone https://github.com/shorna66/UniMarket.git
cd UniMarket

# Student app
cd uni_market
flutter pub get
flutter run

# Admin app (new terminal)
cd ../uni_market_admin
flutter pub get
flutter run -d chrome
```

## Configuration

Create your own Firebase project and generate the config with the FlutterFire CLI:

```bash
dart pub global activate flutterfire_cli
flutterfire configure --project=YOUR_FIREBASE_PROJECT_ID
```

Then set your own values in:

- `lib/services/cloudinary_service.dart` — Cloudinary cloud name and unsigned upload preset
- `lib/config/sslcommerz_config.dart` — SSLCommerz store credentials (use sandbox for testing)

## Build

```bash
flutter build web --release      # Web
flutter build apk --release      # Android APK
```

## Security Notes

- Do not commit `key.properties`, `*.jks` keystores, or real payment credentials. Add them to `.gitignore`.
- For production, create SSLCommerz payment sessions through a backend (for example Firebase Cloud Functions) instead of the mobile client.
- Deploy Firestore rules with `firebase deploy --only firestore:rules`.

