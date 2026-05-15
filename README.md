Examples:

2 hours pump repair = 2 skill points
4 hours welding work = 4 skill points
3 hours solar repair = 3 skill points
Swap Offers
Users can offer one service in exchange for another.
<div align="center">

<img src="https://github.com/user-attachments/assets/6d553d51-2657-4550-83af-2621870282e4" width="18%">
<img src="https://github.com/user-attachments/assets/84254b8c-44fb-4a3e-8686-b84b9ba78eb8" width="18%">
<img src="https://github.com/user-attachments/assets/3d084c3d-a87c-4b90-90a0-799126e67780" width="18%">
<img src="https://github.com/user-attachments/assets/e8e714a0-9b68-42a3-a33c-6c2a879d7e00" width="18%">
<img src="https://github.com/user-attachments/assets/15fe39a7-4bee-4bb0-b199-5f6f8f64970f" width="18%">

</div>
Example:

Lakshmi offers tailoring work
in exchange for
Ravi's solar repair service
Swap offers include:

Offered skill
Requested skill
Number of hours
Skill point value
Offer status
Confirmation status
Trust Score
Trust score increases when both users confirm that a swap was completed successfully.

Both users confirm swap
        ↓
Swap marked completed
        ↓
Trust score increases
This helps the community identify reliable technicians and service providers.

Chat-Like Negotiation
Users can negotiate details before confirming a swap.

They can discuss:

Time
Location
Required tools
Number of hours
Skill point value
Service expectations
Screens In The App
Screen	Description
Home	Shows greeting, skill points, trust score, and nearby needs
Needs	Displays all need posts with skill-based filtering
Offers	Shows swap offers with negotiate and confirm actions
Profile	Displays user skill profile, wallet, and trust details
Negotiation	Chat-like screen for discussing swap details
Tech Stack
Technology	Usage
Kotlin	Main app programming language
XML	UI layouts
Material Design	Modern Android components
Firebase Firestore	Cloud database
Firebase Auth	Anonymous user sign-in
RecyclerView	Lists for needs, offers, and messages
CardView	Beautiful service cards
ViewBinding	Type-safe view access
Fragments	Modular screen structure
Bottom Navigation	Main app navigation
Firebase Collections
The app is designed around these Firestore collections:

profiles
needs
offers
negotiations
profiles
Stores user skill profile data.

needs
Stores community service need posts.

offers
Stores swap offers between users.

negotiations
Stores chat-like messages for each swap offer.

Project Structure
Skill-Exchange/
│
├── app/
│   ├── build.gradle.kts
│   ├── google-services.json
│   │
│   └── src/main/
│       ├── AndroidManifest.xml
│       │
│       ├── java/com/rural/skill_exchange/
│       │   ├── MainActivity.kt
│       │   │
│       │   ├── data/
│       │   │   ├── FirebaseRepository.kt
│       │   │   └── SampleData.kt
│       │   │
│       │   ├── model/
│       │   │   ├── SkillProfile.kt
│       │   │   ├── NeedPost.kt
│       │   │   ├── SwapOffer.kt
│       │   │   └── ChatMessage.kt
│       │   │
│       │   └── ui/
│       │       ├── home/
│       │       ├── needs/
│       │       ├── offers/
│       │       ├── profile/
│       │       └── chat/
│       │
│       └── res/
│           ├── layout/
│           ├── drawable/
│           ├── menu/
│           ├── values/
│           └── xml/
│
├── firestore.rules
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
Business Logic
Skill Points
val skillPoints = hours
Every service hour directly becomes one skill point.

Trust Score
Trust score improves only after both sides confirm the swap.

Requester confirms
Helper confirms
        ↓
Swap completed
        ↓
Trust score increases
Need Filtering
Need posts can be filtered by required skill.

Example filters:

Solar repair
Pump service
Welding
Electrical
How To Run
Open the project in Android Studio.
Sync Gradle.
Replace the placeholder Firebase config:
app/google-services.json
with your real Firebase Android config.

Enable Firebase Authentication.
Enable Firestore Database.
Run the app on an emulator or Android device.
Firebase Setup
Create a Firebase project and add an Android app using this package name:

com.rural.skill_exchange
Then download google-services.json and place it inside:

app/google-services.json
Enable:

Firebase Authentication
Anonymous sign-in
Cloud Firestore
Firestore Rules
A basic authenticated-user rule file is included:

firestore.rules
For production, improve rules based on real user ownership and privacy requirements.

Why Skill-Exchange Matters
Many rural technicians and workers have valuable skills but may not always have easy access to cash-based service markets.

Skill-Exchange supports:

Local self-employment
Skill-based earning
Community cooperation
Trust-based service exchange
Rural technician visibility
Fair time-based barter
Example Use Cases
A solar technician repairs an inverter and earns skill points.
A farmer offers tractor tilling in exchange for pump repair.
A tailor exchanges stitching work for electrical repair.
A welder helps build a cart and receives farm labor support.
A mechanic offers engine repair in return for masonry work.
Future Improvements
Real user login with phone OTP
Location-based technician discovery
Image uploads for need posts
Push notifications
Ratings and reviews
Multi-language support
Offline Firestore sync
Admin dashboard
Payment plus barter hybrid mode
App Vision
Skill-Exchange is built with a simple idea:

Rural communities already have talent.
The app helps people discover it, trust it, and exchange it fairly.
