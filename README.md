# Viva Preparation Guide: AutoFix Car Workshop

Use this file after the presentation. Read parts 1 to 3 first. Then study the five required topics (parts 4 to 8). Part 9 is a question bank. Part 10 lists the weak points of the app, so you can answer them honestly before the teacher finds them.

> **Rule for the viva:** Say what the app really does. If you do not know, say "I used this part, and I can show it in the code." Do not guess.

---

## 1. The app in 60 seconds

**AutoFix Car Workshop** is an Android app (Java, XML layouts, package `com.example.carworkshop`).

- A **customer** registers, browses services, books a date and time, and tracks the order.
- An **admin** (the workshop) sees all orders, changes the status, manages services, and sees revenue.
- Data is stored **locally** (SQLite + SharedPreferences) and **remotely** (Firebase Authentication + Cloud Firestore).
- A small **AI chatbot (AutoBot)** answers questions on the phone, with no server.
- The app shows **notifications** when the workshop changes an order status.
- Money is in **Bangladeshi Taka (৳)**. The customer pays at the workshop.

### Numbers you can quote
| Item | Value |
|---|---|
| Activities | 11 (Splash, Login, Register, Home, Booking, MyBookings, BookingDetail, Premium, Settings, Chat, Admin) |
| Services (default) | 6 (Oil Change, Tire Rotation, Brake Inspection, Diagnostics, AC Service, Executive Detailing) |
| SQLite tables | 2 (`services`, `bookings`), database version 3 |
| Firestore collections | 4 (`users`, `bookings`, `services`, `admins`) |
| Free plan limit | 2 active bookings |
| Chatbot intents | 40 (plus a car-trouble knowledge base) |
| Thread pool | 3 threads (`AppExecutors`) |

---

## 2. Project map (where is what)

```
app/src/main/java/com/example/carworkshop/
├── CarWorkshopApp.java        Application class: creates channels, starts the live listener
├── ui/                        Activities
│   ├── SplashActivity         Animated ASCII car, checks the saved session
│   ├── LoginActivity          Customer / Admin login (RadioGroup)
│   ├── RegisterActivity       Sign up with phone number
│   ├── HomeActivity           Service list, Refresh, Logout, Ask AutoBot
│   ├── BookingActivity        Booking form
│   ├── MyBookingsActivity     Customer's orders + Refresh button
│   ├── BookingDetailActivity  Status, token, Call, Directions, Cancel
│   ├── PremiumActivity        Free vs Premium
│   ├── ChatActivity           AutoBot screen
│   ├── AdminActivity          Dashboard / Bookings / Services / Customers tabs
│   └── adapter/               ServiceAdapter, BookingAdapter (BaseAdapter)
├── model/                     Booking, CarService, User (POJOs + toMap/fromMap)
├── data/local/DatabaseHelper  SQLite
├── data/remote/FirestoreSyncHelper  Upload and pull of bookings
├── service/SyncService        Foreground service for sync
├── receiver/BootReceiver      Reacts to device boot (stub)
└── util/
    ├── AppExecutors           Thread pool + main-thread handler
    ├── SharedPrefManager      Session storage
    ├── SyncTrigger            Starts a sync (with throttle)
    ├── BookingWatcher         Live Firestore listener + status notification
    ├── NotificationHelper     Channels and notifications
    ├── PlanManager            Free / Premium rules
    ├── SupportBot             AutoBot (the AI)
    ├── CurrencyUtil           ৳ format
    └── AsciiArt, BookingUtil, Constants
firestore.rules                Server security rules
```

---

## 3. One booking from start to end (learn this flow)

1. Customer logs in. **Firebase Auth** checks the email and password. The app saves the session in **SharedPreferences**.
2. `HomeActivity` reads the services from **SQLite** (fast, works offline). It also pulls the newest catalogue from **Firestore** on a background thread.
3. Customer taps **Book Now**. An **explicit Intent** opens `BookingActivity` with **extras** (service id, name, price, premium flag).
4. `PlanManager` checks the rules (free user: max 2 active bookings, no premium-only services).
5. The app creates a `Booking` with status **Pending**, a **token** (like `AF-7K3QX`) and the **price**. It saves it to **SQLite** with `sync_status = PENDING`.
6. `SyncTrigger` starts `SyncService`. The service uploads unsynced bookings to **Firestore** and then pulls remote changes.
7. The admin sees the order in `AdminActivity`. The admin taps **Confirm**. The app writes `status`, `adminNote` and `updatedAt` to Firestore.
8. The customer's phone has a **snapshot listener** (`BookingWatcher`). It gets the change, updates SQLite, shows a **notification**, and sends a **broadcast** so the open screen refreshes.

---

## 4. Topic 1: Activity + Intent + Layouts

### Concepts to know
- **Activity** = one screen with a lifecycle (`onCreate → onStart → onResume → onPause → onStop → onDestroy`).
- **Layout** = an XML file that describes the UI. `setContentView(R.layout.activity_home)` inflates it.
- **Intent** = a message that starts a component or carries data.
  - **Explicit Intent**: names the target class. `new Intent(this, BookingActivity.class)`.
  - **Implicit Intent**: names an action. The system finds an app that can do it.
  - **Extras**: key/value data inside an Intent (`putExtra` / `getStringExtra`).
- **Intent flags**: `FLAG_ACTIVITY_NEW_TASK | FLAG_ACTIVITY_CLEAR_TASK` clear the back stack (used after login and logout, so Back does not return to a closed session).

### Where we used them
| Use | File | Detail |
|---|---|---|
| Explicit Intent + extras | `HomeActivity` → `BookingActivity` | Extras: `EXTRA_SERVICE_ID`, `EXTRA_SERVICE_NAME`, `EXTRA_SERVICE_PRICE`, `EXTRA_IS_PREMIUM_ONLY` |
| Explicit Intent + extra | `MyBookingsActivity` → `BookingDetailActivity` | Extra: `EXTRA_BOOKING_ID`. The detail screen reloads the booking from SQLite by id. |
| Clear the back stack | `LoginActivity`, `RegisterActivity`, `HomeActivity.logout()` | `NEW_TASK \| CLEAR_TASK` |
| **Implicit Intent: dial** | `BookingDetailActivity`, `AdminActivity`, `ChatActivity` | `ACTION_DIAL` with `tel:` (no permission needed, because the user presses the call button) |
| **Implicit Intent: map** | `BookingDetailActivity`, `ChatActivity` | `ACTION_VIEW` with a `geo:` URI |
| Intent from a notification | `NotificationHelper` | A `PendingIntent` that opens `BookingDetailActivity` |
| Broadcast Intent | `Constants.ACTION_BOOKINGS_UPDATED` | Tells open screens to reload (see part 6) |
| Launcher Intent | `SplashActivity` | `MAIN` + `LAUNCHER` in the manifest |

`<queries>` in the manifest declares `DIAL` and `VIEW` so Android 11+ package visibility works.

### Layouts
- Layouts are **XML**, mostly `LinearLayout` with `ListView` (as the course requires). Files: `activity_*.xml` for screens and `item_*.xml` for list rows.
- **Adapters:** `ServiceAdapter` and `BookingAdapter` extend `BaseAdapter`. `getView()` inflates `item_car_service.xml` / `item_booking.xml` and **reuses** `convertView` (recycling).
- `ChatActivity` uses an anonymous `BaseAdapter` with `item_chat_message.xml`. A `FrameLayout` gravity puts user bubbles right and bot bubbles left.
- **Admin screen** uses one activity with 4 tabs. It switches views, instead of using 4 activities.
- **Drawables** (`bg_card`, `bg_chip`, `bg_bubble_user`, `bg_bubble_bot`) give rounded shapes with XML only.
- Resources: `strings.xml` (text, ৳ format), `colors.xml`, `dimens.xml`.

### Likely questions
- *Why not use fragments?* The course scope uses activities. The admin tabs switch view groups inside one activity.
- *What happens to an Activity when you rotate?* It is destroyed and recreated. Our data is in SQLite, so the screen reloads it in `onCreate/onResume`.
- *Explicit vs implicit?* See above. Dial and map are implicit.
- *Why `exported="false"`?* Only the launcher (`SplashActivity`) and `BootReceiver` must be reachable from outside. Other screens stay private (Android 12+ requires the attribute).
- *Why do you register the receiver in `onResume` and remove it in `onPause`?* A receiver that stays registered leaks the Activity. We only need updates while the screen is visible.

---

## 5. Topic 2: Storage (Local + Remote)

### 5.1 Local storage
**SharedPreferences** (`SharedPrefManager`) keeps small session values:
`is_logged_in, user_id, user_email, user_name, user_phone, is_admin, is_premium, notifications_enabled, reminders_enabled`.
Mode `MODE_PRIVATE`. Cleared on logout.

**SQLite** (`DatabaseHelper extends SQLiteOpenHelper`, file `car_workshop.db`, version **3**):

| Table | Columns (main) |
|---|---|
| `services` | id, name, description, base_price, is_premium_only, duration_minutes, icon_name |
| `bookings` | id, user_id, service_id, service_name, date, time_slot, car_make_model, license_plate, notes, status, is_priority, **sync_status**, created_at, **updated_at**, customer_name, customer_phone, token, price, admin_note |

- `onCreate` makes the tables and **seeds the 6 default services**.
- `onUpgrade` uses **additive migrations** (`ALTER TABLE ... ADD COLUMN`). This keeps the user's data when the version grows (v2 → v3 added name, phone, token, price, admin note).
- Singleton `getInstance()`. `insertOrUpdateBooking` uses `CONFLICT_REPLACE`.
- `clearUserData()` runs on logout, so the next user does not see old orders.

### 5.2 Remote storage (the "remote server")
We use **Firebase** (Google). We do not run our own server.

| Service | Job |
|---|---|
| **Firebase Authentication** | Email + password accounts. Gives every user a `uid`. |
| **Cloud Firestore** | NoSQL cloud database. Data is in **collections** of **documents**. |
| **Security Rules** (`firestore.rules`) | Run on Google's server. They decide who can read and write. |

Collections:
- `users/{uid}`: name, email, phone, `isPremium`.
- `bookings/{id}`: the same fields as SQLite, plus `userId`, `status`, `adminNote`, `updatedAt`.
- `services/{id}`: the catalogue. The admin edits it. The customer app pulls it.
- `admins/{uid}`: a document exists only for admins. The rules and the admin login check use it.

**How the app talks to Firestore:** the Firebase SDK uses HTTPS/gRPC to the project in `google-services.json`. Calls are **asynchronous** (`Task` with `addOnSuccessListener`). The SDK keeps its own offline cache too.

**Admin check:** at login the app signs in with Firebase Auth. Then it reads `admins/{uid}`. If the document exists, the user is an admin. A customer account cannot read it for another uid (rule: `allow get: if request.auth.uid == uid`).

### 5.3 Offline-first sync
1. **Write local first.** The booking goes to SQLite with `sync_status = 0` (pending).
2. `FirestoreSyncHelper.uploadUnsyncedBookings` sends all pending rows. On success it sets `sync_status = 1`.
3. `pullRemoteBookings` reads `bookings where userId == me`. It applies each remote booking with `BookingWatcher.applyRemote`.
4. **Conflict rule: last write wins** by `updatedAt`. The remote copy replaces the local copy only if `remote.updatedAt > local.updatedAt`.
5. A new booking that exists only remotely is inserted.

### 5.4 Security rules (explain in your own words)
- A user reads **only own** orders; an admin reads all.
- A new order must have `userId == auth.uid` and `status == 'Pending'` (nobody can create a Confirmed order).
- A customer may only change an order to **Cancelled**, and only if it is Pending or Confirmed. The admin note must not change.
- A user cannot change `isPremium` on their own account. Only an admin can.
- Only an admin writes `services`.
- `admins` cannot be written from any client.

### Likely questions
- *Why both SQLite and Firestore?* SQLite = speed and offline use. Firestore = shared truth for the customer and the admin.
- *SharedPreferences vs SQLite?* Preferences = a few key/value settings. SQLite = structured, many rows, queries.
- *What is SQL injection and are you safe?* We use parameterized helpers (`query`, `insert`, `?` args), not string concatenation of user input.
- *What if two devices edit the same order?* Last write wins by `updatedAt`. It is simple and it has a known weakness (clock differences).
- *Why is `price` stored in the booking?* So the revenue stays correct even if the admin later changes the service price.
- *How is the password stored?* Firebase stores it. The app never saves the password.
- *Is the Firebase API key a secret?* No. It only identifies the project. **Security Rules** protect the data.

---

## 6. Topic 3: Threads

### Why
Android runs the UI on the **main (UI) thread**. A long task there freezes the screen and can cause **ANR** (Application Not Responding). Android also throws `NetworkOnMainThreadException` for network work on the main thread. SQLite and network work must go to **background threads**.

### What we use: `AppExecutors`
```java
diskIO  = Executors.newFixedThreadPool(3);        // background worker threads
mainThread = new Handler(Looper.getMainLooper()); // post back to the UI thread
```
Pattern used everywhere:
```java
AppExecutors.getInstance().diskIO().execute(() -> {
    List<Booking> list = db.getAllBookingsForUser(uid);   // background
    AppExecutors.getInstance().mainThread().execute(() -> {
        adapter / views update                              // UI thread
    });
});
```

### Where
| Place | Background work | Back to UI |
|---|---|---|
| `MyBookingsActivity.loadBookings` | SQLite query | Set adapter |
| `HomeActivity.loadServices / syncServicesFromCloud` | SQLite + Firestore result | Refresh the list |
| `FirestoreSyncHelper` | SQLite reads and writes after each Firestore callback | Callback |
| `BookingWatcher` | Apply remote changes to SQLite | Broadcast |
| `ChatActivity.send` | `SupportBot.reply()` (reads SQLite) + a short typing delay | Add the bot message and chips |
| `SyncService` | Starts the sync chain | Stops itself at the end |

Important detail: **Firestore callbacks arrive on the main thread.** So inside them we hop to `diskIO` before we touch SQLite.

### Other thread-related items
- `SyncTrigger.requestSync` is `synchronized` on a lock and **throttles** to one sync every 15 seconds (`MIN_INTERVAL_MS`), to avoid duplicate work.
- `SyncService` is a **foreground service** (`FOREGROUND_SERVICE_DATA_SYNC`) so Android lets the sync finish. If Android refuses to start it (Android 12+ background limits), the code **falls back** to a direct sync. This was a real crash we fixed (`ForegroundServiceDidNotStart`).
- `BroadcastReceiver` runs on the main thread. It only triggers a reload, which then uses `diskIO`.
- The chatbot's `Thread.sleep(…)` is on the background thread only (it gives a "typing" effect). It never blocks the UI.

### Likely questions
- *Why 3 threads?* Enough for parallel disk and sync work on a phone. More threads add overhead.
- *Why not `AsyncTask`?* It is deprecated. `Executor` + `Handler` is the modern replacement (Kotlin coroutines are another option).
- *What is a race condition here?* Two syncs at once could upload the same booking twice. The throttle reduces this, and the document id is the booking id, so a duplicate write only overwrites.
- *What is the difference between a Service and a Thread?* A Service is an Android component with a lifecycle (it keeps the process important). A Thread runs code. A Service does not create a thread by itself.
- *What does `diskIO` mean?* Just a name for the background pool (disk and network work).

---

## 7. Topic 4: Notification

### Where notifications appear in the app
| Notification | Trigger | Method |
|---|---|---|
| **Booking status changed** (Confirmed / Completed / Cancelled, with admin note) | The Firestore listener or a refresh sees a new status | `NotificationHelper.showBookingStatusChangedNotification` |
| Booking created | After the customer books | `showBookingCreatedNotification` |
| Premium welcome | After upgrade | `showPremiumPurchasedNotification` |
| Sync (ongoing, low priority) | While `SyncService` runs | Foreground-service notification |
| Reminder (24 hours before) | The method exists; scheduling is **not** finished (see part 10) | `showReminderNotification` |

### How the status notification works (the answer to "how do you make notifications?")
1. The admin presses Confirm. `AdminActivity` runs `update("status", ..., "adminNote", ..., "updatedAt", now)` on `bookings/{id}`.
2. On the customer phone, `BookingWatcher` has a **Firestore snapshot listener**: `collection("bookings").whereEqualTo("userId", uid).addSnapshotListener(...)`. Firestore pushes the change over its open connection in real time.
3. `BookingWatcher.applyRemote` compares the remote copy to SQLite. If the remote `updatedAt` is newer, it saves the new copy. If the **status text changed**, it calls `showBookingStatusChangedNotification`.
4. It sends the `ACTION_BOOKINGS_UPDATED` broadcast. Open screens (`MyBookingsActivity`, `BookingDetailActivity`) reload.
5. Tapping the notification opens `BookingDetailActivity` for that booking (`PendingIntent`).

The listener starts in `CarWorkshopApp.onCreate()` (when a customer is logged in) and again in `HomeActivity.onResume()`. It stops on logout. The **Refresh** buttons call `SyncTrigger.forceSync`, which uses the same pull path and the same notification logic.

### Android notification concepts
- **Notification channel** (Android 8+): the user controls each channel in system settings. We have `booking_updates` (HIGH importance), `reminders` (HIGH), `sync` (LOW).
- **`NotificationCompat.Builder`**: title, text, small icon, `BigTextStyle` for the long text and the admin note, `setAutoCancel(true)`.
- **`NotificationManagerCompat.notify(id, notification)`**: shows it. The id decides if it replaces an old one (`booking id hash + 1` for status).
- **`POST_NOTIFICATIONS`** runtime permission (Android 13+): `HomeActivity` asks with `ActivityResultContracts.RequestPermission`. We also catch `SecurityException`.
- **`PendingIntent`** with `FLAG_IMMUTABLE | FLAG_UPDATE_CURRENT`: lets the system start our Activity later.
- **Foreground-service notification**: required to run `SyncService` in the foreground.

### The honest limit (say this before the teacher asks)
The listener lives in the app **process**. If Android or the user kills the app completely, no notification comes. The professional solution is **Firebase Cloud Messaging (FCM)** push. It needs a server component (a Cloud Function or Admin SDK) to send the push when the admin updates an order. That requires the Firebase **Blaze** plan. We list it as future work.

### Likely questions
- *Push vs local notification?* Local = the app builds it itself (ours). Push = a server sends it through FCM.
- *Why a channel?* Required on Android 8+. Without it, nothing shows.
- *Why do you compare status before you notify?* To avoid a notification on every sync or on the first download of old orders.
- *What happens on Android 13 if the user denies the permission?* The notification does not show. The app still works and the data still updates.

---

## 8. Topic 5: Business Model

### Problem and customer
- **Problem:** small workshops lose time with phone calls and paper. Customers do not know the order status.
- **Customers:** car owners in Bangladesh (mostly Dhaka), and small to medium workshops.
- **Value to the customer:** book anytime, track the order, get notified, ask the bot, see the price in ৳ first.
- **Value to the workshop:** fewer calls, no lost orders, a live dashboard, revenue figures, the customer's phone number on every order.

### Revenue streams
1. **Service income:** the workshop earns the service price (৳ 1,000 to ৳ 6,000 in our catalogue). The customer pays at the workshop (cash, bKash or Nagad).
2. **Premium subscription (freemium):** a paid plan for customers.
3. **Possible B2B model:** a monthly fee from each workshop for the admin tools (SaaS). Not in the current app.

### Freemium rules (in code: `PlanManager`)
| | Free | Premium |
|---|---|---|
| Active bookings | max **2** | unlimited |
| Priority slots | no | yes |
| Premium-only services (Full System Diagnostics, Executive Detailing) | no | yes |

**Why it works:** free users try the product. Heavy users and users of high-value services pay to upgrade. The limit of 2 active bookings creates a reason to upgrade.

### Business Model Canvas (short)
| Block | Content |
|---|---|
| Customer segments | Car owners, small workshops |
| Value proposition | Fast booking, live status, notifications, AI help, transparent ৳ prices |
| Channels | Play Store, workshop counter (QR code), social media |
| Customer relationship | In-app notifications, AutoBot, phone call to the workshop |
| Revenue streams | Service fees, Premium plan, (workshop SaaS fee) |
| Key resources | App, Firebase backend, workshop staff |
| Key activities | App development, catalogue upkeep, support |
| Key partners | Firebase/Google, mobile payment providers (bKash, Nagad), parts suppliers |
| Cost structure | Firebase usage, developer time, marketing, support |

### Honest note about Premium in the app
The Premium **purchase screen is a simulation**. There is no real payment gateway. Our Firestore rules do **not** allow a customer to change their own `isPremium` (this prevents cheating). So the real path is: **the admin grants Premium** in the Customers tab. In production, a payment provider (or Google Play Billing) would confirm the payment on a server, and the server would set `isPremium`.

### Likely questions
- *How does this app make money?* Service fees for the workshop and a Premium plan.
- *Who pays for Firebase?* The free (Spark) plan covers a small workshop. More users need Blaze (pay as you use).
- *Competitors?* Phone calls, Facebook pages, general booking apps. We focus on one workshop's workflow and give live status and AI support.
- *Risks?* Low trust in online payment, workshops that do not want to change, internet quality. Offline-first design helps with the last one.
- *Why pay at the workshop?* Trust and simplicity. Online payment is a future step.

---

## 9. The chatbot (AutoBot): "How did you add AI?"

### Short answer
AutoBot is a **machine-learning text classifier** that runs **on the phone**. It is a **multinomial Naive Bayes** model (bag of words). It is trained at app start from labelled example sentences in code. There is no server, no internet, and no API key. Answers use live data from SQLite.

### Pipeline (`util/SupportBot.java`, UI in `ChatActivity`)
1. **Confirmation check:** if the bot asked "Cancel this booking?", it reads yes or no.
2. **Calculator:** a small recursive-descent parser answers `12 * (3 + 4)`.
3. **Symptom diagnosis:** a keyword-scored knowledge base (brake, overheating, AC, warning light, ...) gives advice and recommends a service.
4. **Intent classification:**
   - Tokenize: lowercase, remove stop words, simple stemming.
   - **Typo fix:** a word not in the vocabulary snaps to the closest known word (Levenshtein distance 1 or 2).
   - **Sentence match:** very similar to a training example (Jaccard ≥ 0.6) → that intent. This is why "hi" and "what can you do" work.
   - **Naive Bayes:** `P(intent | words) ∝ P(intent) · Π P(word | intent)`, with **Lidstone smoothing** (α = 0.1) so unseen combinations do not give zero. Computed in **log space** to avoid underflow. The best intent is the answer if it is confident enough.
5. **Entity extraction:** find which service the user means (synonyms: "tyre" → Tire Rotation).
6. **Memory:** the bot remembers the last service, so "how long does it take?" and "book it" work as follow-ups.
7. **Answer builder:** replies use live data (prices from `services`, status from `bookings`).
8. **Actions:** the reply can include buttons (open the booking screen with Intent extras, call, map, open Premium, cancel). Cancel needs "yes" first.

### What it can do (40 intents + diagnosis)
Greeting, small talk, prices, durations, service details and comparison, booking help, cancel (and real cancel), reschedule, order status, next appointment, spending summary, Premium info and status, payment, contact, hours (open now?), location, token, offers, warranty, pickup, documents, parts, recommend, maintenance schedule, tips, jokes, time, complaint, refresh help, account help, privacy, thanks, bye, calculator, car-problem diagnosis.

### Is it really AI?
Yes: it **learns its parameters from labelled data** (supervised learning). It is a classic ML method, not a deep neural network. The teacher mentioned "a small CNN". A CNN would need a bigger dataset, training outside the app, and a TensorFlow Lite model. Naive Bayes works well on a small dataset, trains in milliseconds, and needs no library. State this clearly.

### Likely questions
- *Why Naive Bayes?* Small data, fast, explainable, runs offline, no dependencies.
- *Why "naive"?* It assumes words are independent given the intent. It is false in language, but it works well in practice for intent detection.
- *What is smoothing?* Add a small count α to every word so an unseen word does not make the probability zero.
- *How do you train?* The `TRAINING` array holds example sentences per intent. `train()` counts words per intent. That is the whole training.
- *What is the accuracy?* We tested by hand with about 30 messages. We did not measure accuracy on a held-out test set. Do not quote a percentage.
- *What did you do when it said "I am not sure" to "hi"?* (This really happened.) With 40 classes and tiny α, the probability of a one-word message was spread out and fell under the threshold. We added a sentence-similarity step and a "clear winner" rule.
- *Privacy?* Nothing leaves the phone. It does not learn from the user's chats.
- *How would you improve it?* More training examples, Bangla support, a TensorFlow Lite model, or a cloud LLM with a safe backend.

---

## 10. Weak points: know them before the teacher asks

| Weak point | True answer |
|---|---|
| Notifications stop if the app is killed | We use a Firestore listener, not FCM. FCM is the future step. |
| Reminder notification (24 h) | The notification method exists. The scheduling (AlarmManager / WorkManager) is not finished, and `BootReceiver` is a stub. |
| Premium purchase is simulated | Yes. Only the admin can set Premium, because of our security rules. |
| Settings screen is empty | Not linked from the UI. Future work. |
| Workshop phone `18005550199` is a sample | Replace it with the real number in `Constants.java`. |
| Admin password was weak (`123456`) | Change it in Firebase Authentication before any real use. |
| Chatbot accuracy not measured | Manual tests only. |
| Last-write-wins sync | Simple. A clock error can pick the wrong copy. Server timestamps would be better. |
| `ListView` and `BaseAdapter` | Chosen for the course scope. `RecyclerView` is the modern choice. |
| Refresh is manual for the home screen service list | It also refreshes on `onResume`. |

---

## 11. Question bank (quick answers)

**General**
1. *Why did you choose this project?* Workshops lose orders on paper. Customers want status. It shows all course topics.
2. *What is the hardest bug you fixed?* Three examples: a `ClassCastException` (ScrollView cast to LinearLayout) on admin launch; a foreground-service crash on Android 12+; a security-rule bug that would have rejected every booking.
3. *What would you do with more time?* FCM push, real payment, reminder scheduling, a larger chatbot dataset, `RecyclerView`.

**Android basics**
4. *Activity lifecycle?* `onCreate, onStart, onResume, onPause, onStop, onDestroy`. We load data in `onResume` and register receivers there.
5. *What is a Context?* A handle to app resources and system services. We use `getApplicationContext()` in singletons to avoid leaking an Activity.
6. *What is a BroadcastReceiver?* A component that gets broadcast Intents. We use one for `ACTION_BOOKINGS_UPDATED` and for boot.
7. *Service types?* Started, bound, foreground. `SyncService` is a started foreground service.
8. *What is `AndroidManifest.xml`?* It declares activities, services, receivers, permissions, and the launcher.
9. *Which permissions?* `INTERNET`, `ACCESS_NETWORK_STATE`, `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE(_DATA_SYNC)`, `RECEIVE_BOOT_COMPLETED`.
10. *What is `Serializable` on `Booking`?* It allows the object to pass inside an Intent. We pass the id instead and reload from SQLite (safer and smaller).

**Firebase**
11. *What is a snapshot listener?* A live query. Firestore calls our code again each time the matching data changes.
12. *Firestore vs SQL?* Firestore is NoSQL: documents in collections, no joins, rules instead of a DB user.
13. *How do you stop a customer from reading other orders?* Rule: `resource.data.userId == request.auth.uid || isAdmin()`.
14. *How does the admin login differ?* Same Firebase Auth. Then the app checks that `admins/{uid}` exists. If not, it signs out and shows an error.

**Design**
15. *Why store `adminNote`?* The admin can explain a status (for example, "Part arrives tomorrow"). The customer sees it in the notification and the detail screen.
16. *How is the token made?* `BookingUtil.newToken()` makes `AF-` plus 5 characters from a `SecureRandom`. The alphabet has no 0/O/1/I, so people can read it over the phone. It is a reference, not a secret. The same class validates Bangladeshi mobile numbers (`01[3-9]` + 8 digits) with a regex.
17. *Why `updatedAt` on every change?* For sync conflict rules and for notification decisions.

---

## 12. Demo script (3 minutes)

1. **Splash and login.** Show customer and admin modes.
2. **Customer:** open Home, tap **Book Now**, fill the form (note the phone field), confirm. Show the token.
3. **My Bookings:** the order shows **Pending**. Tap **⟳ Refresh**.
4. **Admin device/session:** open the order, tap **Confirm**, add a note.
5. **Customer:** the notification arrives. Tap it → the detail screen shows **Confirmed** and the note.
6. **Chatbot:** type "hi", "my brakes squeal", "price of tyre rotation", "cancel my latest booking" → "yes".
7. **Admin Dashboard:** show revenue and counts. Mark an order **Completed** and show revenue grow.

Have a backup: a short screen recording on your phone, in case the network fails. Airplane mode also demonstrates the **offline** booking and the later **sync**.

---

## 13. Last-minute cheat sheet

- **Local:** SharedPreferences (session) + SQLite (`services`, `bookings`, v3).
- **Remote:** Firebase Auth + Firestore (`users`, `bookings`, `services`, `admins`) + Security Rules.
- **Sync:** write local first → upload pending → pull remote → last write wins by `updatedAt`.
- **Threads:** `AppExecutors` (3 background threads + main-thread Handler). Firestore callbacks come on the main thread, so hop to `diskIO` for SQLite.
- **Notification:** Firestore snapshot listener → compare status → `NotificationCompat` on channel `booking_updates` → `PendingIntent` to `BookingDetailActivity`. Android 13 needs `POST_NOTIFICATIONS`.
- **Intent:** explicit with extras (Home → Booking, MyBookings → Detail), implicit (DIAL, VIEW geo), flags (`CLEAR_TASK`), broadcast (`ACTION_BOOKINGS_UPDATED`).
- **Chatbot:** on-device Naive Bayes + typo fix + sentence match + entity + memory + live data + actions.
- **Business:** freemium. Free = 2 active bookings. Premium = unlimited + priority + premium-only services. Revenue = service fees + Premium (+ workshop SaaS later). Currency ৳.
- **Be honest about:** no FCM, reminder not scheduled, Premium payment simulated, no accuracy metric.


