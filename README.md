UniMarket — Campus Marketplace & Rental PlatformA peer-to-peer campus marketplace for students and faculty of Noakhali Science and Technology University (NSTU). Users can buy, sell, rent, and exchange textbooks, electronics, dorm essentials, and everyday items within the university community.Group project developed at the Institute of Information Technology (IIT), NSTU.Repository: github.com/shorna66/UniMarketOriginal Team Repository: github.com/AyorafHossain/UniMarket_SPL2_ProjectOverviewThe platform consists of two Flutter applications:uni_market (Student / Seller App — Android, iOS, Web):Supports item browsing, product listing, real-time messaging, order management, rental and item-exchange requests, support tickets, and SSLCommerz payments.uni_market_admin (Admin Console):Provides an analytics dashboard, category management, listing moderation, payout approval, user management, and support ticket handling.Key FeaturesMulti-Mode Trading: Buy, sell, rent, and exchange items within the campus community.Real-Time Communication: One-to-one chat supporting text, image, video, and audio sharing.Push Notifications: Instant alerts powered by Firebase Cloud Messaging (FCM).Order & Request Tracking: End-to-end management for purchases, rentals, and exchange proposals.User Engagement & Support: Product reviews, wishlist, and an integrated support ticket system.Payment Gateway: SSLCommerz V4 integration (sandbox mode) via WebView checkout.Campus Access Control: NSTU student email gating for sign-up alongside Google Sign-In.Admin Moderation: Ban/unban users, approve seller payouts, moderate listings, and manage categories.Tech StackAreaTechnologyFrameworkFlutter, DartState ManagementProvider (ChangeNotifier, ChangeNotifierProxyProvider)AuthenticationFirebase Authentication (Email/Password, Google Sign-In)DatabaseCloud Firestore (with security rules)NotificationsFirebase Cloud Messaging (FCM)Media StorageCloudinary (unsigned uploads)PaymentsSSLCommerz V4 (WebView checkout)Charts & Analyticsfl_chartArchitectureBoth applications follow a clean, four-layer architecture:Presentation: UI screens and reusable widgets.State: Provider classes (Auth, Cart, User, Navigation).Services: Business logic and API wrappers (Auth, Product, Order, Chat, Cloudinary, Payment).Cloud APIs: Cloud Firestore, Firebase Auth, Cloudinary, and SSLCommerz.Note: There is no custom backend server. Data security and role-based access control are enforced via Cloud Firestore security rules and client-side service layers.Repository StructureUniMarket/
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
Getting StartedPrerequisitesFlutter SDK 3.24 or higherJDK 17Android Studio or VS Code with the Flutter extensionRun the Applicationsgit clone https://github.com/shorna66/UniMarket.git
cd UniMarket
1. Student App (uni_market):cd uni_market
flutter pub get
flutter run
2. Admin Console (uni_market_admin — in a new terminal):cd ../uni_market_admin
flutter pub get
flutter run -d chrome
ConfigurationCreate your own Firebase project and generate the configuration using the FlutterFire CLI:dart pub global activate flutterfire_cli
flutterfire configure --project=YOUR_FIREBASE_PROJECT_ID
Update the following files with your credentials:lib/services/cloudinary_service.dart — Add your Cloudinary cloud name and unsigned upload preset.lib/config/sslcommerz_config.dart — Add your SSLCommerz store credentials (use sandbox credentials for testing).Buildflutter build web --release      # Web build
flutter build apk --release      # Android APK build
Security NotesNever commit key.properties, *.jks keystores, or live payment credentials to version control; ensure they are listed in .gitignore.For production deployments, generate SSLCommerz payment sessions through a secure backend (e.g., Firebase Cloud Functions) rather than directly from the mobile client.Deploy Firestore security rules using:firebase deploy --only firestore:rules
Admin SetupTo grant admin access to the first account, open the users/{uid} document in Cloud Firestore and manually set:role: "admin"isActive: true
