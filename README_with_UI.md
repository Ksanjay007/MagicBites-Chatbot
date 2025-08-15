# MagicBites Chatbot

MagicBites Chatbot is an Android application designed to provide an interactive chatbot experience for food-related conversations — such as menu browsing, order assistance, and customer queries.
Built using **Kotlin** and **AndroidX**, the app offers a modern UI, smooth user interaction, and is structured with modern Android development best practices.

---

## 📌 Features
- Interactive chatbot interface for user conversations
- Material Design components for a clean, modern UI
- Responsive layout with **ConstraintLayout**
- AndroidX support for backward compatibility and lifecycle management
- Gradle Kotlin DSL build system for organized dependency management

---

## 🛠 Tech Stack
- **Language:** Kotlin
- **Framework:** AndroidX
- **UI Components:** Material Design, ConstraintLayout
- **Build Tool:** Gradle (Kotlin DSL)
- **IDE:** Android Studio
- **Minimum SDK:** 24
- **Target SDK:** 34
- **Testing:** JUnit, Espresso, AndroidX Test

---

## 📦 Dependencies
From `build.gradle.kts`:

```gradle
implementation("androidx.core:core-ktx:1.10.1")
implementation("androidx.appcompat:appcompat:1.6.1")
implementation("com.google.android.material:material:1.9.0")
implementation("androidx.constraintlayout:constraintlayout:2.1.4")
testImplementation("junit:junit:4.13.2")
androidTestImplementation("androidx.test.ext:junit:1.1.5")
androidTestImplementation("androidx.test.espresso:espresso-core:3.5.1")
```

---

## 📂 Project Structure
```
├── .gitignore               # Ignored files for Git
├── build.gradle.kts         # App build configuration (Kotlin DSL)
├── gradle.properties        # Global Gradle settings (JVM args, AndroidX flags)
├── gradlew                  # Gradle wrapper for Linux/Mac
├── gradlew.bat              # Gradle wrapper for Windows
├── local.properties         # Local Android SDK path (ignored in VCS)
├── settings.gradle.kts      # Project name and modules
├── app/                     # Main Android application source
│   ├── src/                 # Java/Kotlin source code
│   ├── res/                 # Layout XMLs, drawables, and other resources
│   └── AndroidManifest.xml  # App manifest file
```

---

## ⚙️ Prerequisites
- **Java JDK 17** or later
- **Android Studio** (latest stable release recommended)
- **Android SDK** installed (Path configured in `local.properties`)
- Internet connection for Gradle dependencies

---

## 🚀 Getting Started

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/magicbites-chatbot.git
cd magicbites-chatbot
```

### 2️⃣ Open in Android Studio
- Go to **File > Open**
- Select the project root directory
- Allow Android Studio to sync the Gradle project

### 3️⃣ Build the project
- From Android Studio: **Build > Make Project**
- Or from terminal:
```bash
./gradlew build   # Linux/Mac
gradlew.bat build # Windows
```

### 4️⃣ Run the app
- Connect an Android device or start an emulator
- Click the **Run ▶** button in Android Studio

---

## 🧪 Running Tests
Run unit tests with:
```bash
./gradlew test
```

Run instrumented Android tests with:
```bash
./gradlew connectedAndroidTest
```

---

## 💬 How It Works
1. When the app launches, the chatbot greets the user and prompts them to choose an option.
2. The available options are:
   - **ORDER** → Start the ordering process.
   - **TRACK** → Check the status of an existing order.
   - **CONTACT** → Reach customer support.
3. Users can also type a custom message in the text box and press **Send** to interact with the bot.

**Example Chatbot UI:**
![Chatbot Screenshot](Screenshot_20241215_164642.png)

---

## 📜 Notes
- The `local.properties` file contains your **Android SDK path** and should not be pushed to GitHub.
- The `.gitignore` file ensures build files, IDE settings, and sensitive data are excluded from version control.
- The Gradle wrapper scripts (`gradlew` and `gradlew.bat`) let you build the project without installing Gradle manually.

---

## 🤝 Contributing
1. Fork this repository
2. Create a new branch (`feature/YourFeature`)
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
