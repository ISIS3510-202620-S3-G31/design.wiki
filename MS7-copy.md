## 1. Value Proposition
 
### 1.1 Base value proposition
For young adults and individuals who want to better recognize, understand, and manage their daily emotions, our application provides a centralized and private emotional toolbox that brings together different coping and reflection exercises in one place. Unlike generic mental health apps that force users into rigid meditation routines or unrealistically assume that people already know how to name their exact emotion upfront, our solution adapts directly to the user immediate mood, context, and energy level. The app makes emotional check-ins easy and stress-free because users do not need to find the perfect label right away. They can log how they feel through quick taps, text, or voice notes, write out their thoughts in a private space without feeling judged, or try situational exercises like the Scream Tank, Tear Collection, Custom Interval Breathing, Body Mapping, or the Achievement Jar. The fundamental value delivered is accessible mental health support that turns everyday emotional check-ins into lasting self-knowledge and balance.
 
### 1.2 Context-aware (CAS) features
Traditional mental health applications may fail during moments of crisis because they operate as static directories that provide the same generic recommendations regardless of the user's context. Our application generates value through its Context-Aware System by reducing cognitive friction and decision fatigue when users may be least able to navigate complex menus. By continuously capturing physical and virtual context cues, such as the time of day, day of the week, interaction pace, microphone and other sensor inputs, previous interactions, and patterns from users with similar profiles, the on-device inference engine evaluates the user's current needs against historical behavioral patterns. This allows the system to proactively surface the exercise that best suits the user's current context instead of forcing an overwhelmed user to search through a broad catalog of options.

Additionally, the system can monitor emotional distress and ambient lighting to dynamically adjust the visual experience by softening contrast and applying our calming Soft Peach and Verdigris palette. The core value generated is immediate and tailored emotional relief, reducing the burden of decision-making while helping protect the user from visual and cognitive overstimulation.

Some of the most important context-aware functionalities for our application are:

* The application switches to offline functionality and stores data locally until the connection is restored.
* The system uses the user's previous interactions and preferences, together with patterns from users with similar profiles, to adapt the tools recommended to the user.
* The application uses microphone input to detect the intensity of the user's scream and dynamically changes the visual feedback according to the detected intensity.

### 1.3 Smart features

Our smart features create unique value by replacing passive writing and reading with active, somatic, sensor-based regulation that differentiates our product from competitors while maintaining strict device privacy. Tools like Blow It Out and Scream Tank use the device’s microphone strictly as an analog volume and airflow duration transducer without recording voice or cloud processing, allow users to physically discharge acute anger or panic by scattering clouds of visual tension on the screen in direct proportion to the intensity of their breathing. For restrictive social environments where watching a screen or using headphones is impossible, such as at a college conference, work meeting, or a crowded bus, Our Breathe and Calm feature provides silent touch guidance through discrete haptic pulses of vibration following a cadence of four, seven, eight, allowing users to quiet their nervous system invisibly with the phone resting inside their pocket. In addition, our intelligent Emotional Detective function interrogates long-term contextual memory to reveal invisible cause-and-effect correlations between recurring daily routines and acute anxiety spikes. The supreme value delivered is practical emotional empowerment through private crisis regulation based on tact and applicable personal perceptions. It's also interactive and doesn't follow fixed rules, but users can find their perfect combination of tools to better understand what they're feeling. Each tool allows you to experience your emotions in a different way until you find the best one for yourself. 

---

# 2. Architectural Decisions

The architecture of our application is created to support our main goals: working with an offline first approach, protecting user privacy by saving all personal notes on the phone, and making it easy to add new tools in the future. We use a Call-Return style with a small group of standard mobile patterns so the user interface, business logic, and local database remain separated.

### 2.1 Architectural Styles

| Style | Layer | Justification | Use in the App |
|---|---|---|---|
| Call-Return | Whole App | Protects user privacy by isolating database access so personal notes and feelings never leave the phone without permission. | The user interface calls methods in the ViewModels, the ViewModels call the Domain logic and Tool Factory, and the Domain calls the Repository to read or write local data, with each layer waiting for the return value. |

### 2.2 Architectural Patterns

| Pattern | Layer | Justification | Use in the App |
|---|---|---|---|
| MVVM | Presentation Layer | Keeps active exercises running smoothly without losing user input or resetting timers during screen rotations, and updates charts automatically. | All screens observe reactive StateFlow streams exposed by ViewModels. For example, during Custom Interval Breathing the ViewModel preserves the active countdown timer when the user rotates the device, and when a check-in is submitted the dashboard screen updates its charts automatically. |
| Repository | Data Layer | Guarantees that the app is offline first so users experiencing acute emotional distress can open tools and log data with zero loading delay. | EmotionRepository serves as the single source of truth for the app. It directly connects to the local Room database to save new check-in entries, retrieve stored Achievement Jar notes, and load tool settings without making any network requests. |

### 2.3 Design Patterns

| Pattern | Layer | Justification | Use in the App |
|---|---|---|---|
| Strategy | Domain Layer | Follows the Open/Closed Principle by allowing the team to add new coping tools in future sprints without modifying the main player screen or navigation code. | Every coping exercise including Scream Tank, Custom Breathing, Tear Collection, Body Mapping, Achievement Jar, Photo of the Day, and Emotional Detective implements the shared EmotionalToolStrategy interface with start, processInput, and complete methods. The single ToolPlayer container executes any active tool through this interface. |
| Factory Method | Domain Layer | Avoids writing large if-else blocks and hardware setup routines inside user interface screens, keeping the view code simple and clean. | The ToolFactory class takes a ToolType parameter and instantiates the concrete strategy, injecting its specific hardware requirements. It initializes the AudioRecordManager for the Scream Tank, configures the VibratorController for Custom Breathing, and connects local database handles for Tear Collection and Achievement Jar. |
| DAO | Data Layer | Isolates raw SQLite queries from business logic so database changes do not break domain rules or user interface components. | EmotionCheckInDao and ToolRecordDao define clean database methods using Room annotations to insert check-in records, query weekly mood history for the dashboard, and fetch random positive notes from the Achievement Jar. |

---

## 2.4 Class Diagram

![Class Diagram](link-to-class-diagram)

| Class or Enumeration | Type | Attributes and Methods | Responsibility |
|---|---|---|---|
| EmotionType | Enumeration | RAGE, ANXIETY, SADNESS, OVERTHINKING, TIREDNESS, CALM | List of emotions the user can select during check-in. |
| IntensityLevel | Enumeration | LOW, MEDIUM, HIGH, CRISIS | Scale of how strong the emotion feels. |
| ToolType | Enumeration | SCREAM_TANK, CUSTOM_BREATHING, TEAR_COLLECTION, BODY_MAPPING, ACHIEVEMENT_JAR, PHOTO_OF_THE_DAY, EMOTIONAL_DETECTIVE | Unique identifiers for all tools in the toolbox. |
| SensoryBodyZone | Enumeration | HEAD, CHEST, STOMACH, SHOULDERS, HANDS | Physical areas used in the Body Mapping exercise. |
| User | Domain Class | id: String, name: String, createdAt: Date | Basic profile data stored locally on the phone. |
| CheckInRecord | Domain Class | id: Long, timestamp: Date, emotion: EmotionType, intensity: IntensityLevel, note: String, energyLevel: Int | Stores a single emotional check-in entry. |
| ContextTag | Domain Class | id: Long, label: String, category: String | Situational tags like Exams, Commute, or Insomnia linked to check-ins. |
| EmotionalToolStrategy | Interface | start(), processInput(), complete() | Common interface implemented by all exercise classes. |
| ScreamTankTool | Domain Class | durationSeconds: Int, peakDecibels: Float, execute() | Uses microphone sensing to let the user blow or scream away tension. |
| BreathingTool | Domain Class | inhaleSeconds: Int, holdSeconds: Int, exhaleSeconds: Int, execute() | Controls custom interval pacing and triggers haptic vibration pulses. |
| TearCollectionTool | Domain Class | cryingCount: Int, reliefNote: String, execute() | Keeps track of crying episodes and allows logging relief notes. |
| BodyMappingTool | Domain Class | selectedZone: SensoryBodyZone, sensation: String, execute() | Lets users tap body zones to map where they physically feel tension. |
| AchievementJarTool | Domain Class | noteTitle: String, noteContent: String, saveNote(), getRandomNote() | Saves small daily wins in a jar and pulls them out on bad days. |
| PhotoOfTheDayTool | Domain Class | photoUri: String, timestamp: Date, savePhoto() | Saves one daily caption-free picture as a visual grounding anchor. |
| EmotionalDetectiveTool | Domain Class | questionStep: Int, detectedTrigger: String, analyzeAnswers() | Guides the user through simple questions to find root triggers. |
| ToolFactory | Factory Class | createTool(toolType: ToolType): EmotionalToolStrategy | Creates the concrete tool object and connects its sensors or timers. |
| EmotionRepository | Repository Class | saveCheckIn(record), getWeeklyHistory(): List | Manages saving and reading records from the local database. |
| EmotionCheckInDao | DAO Interface | insertCheckIn(record), getRecentCheckIns() | SQL queries to read and write check-in data in SQLite. |

---

## 2.5 Components Diagram

![Components Diagram](link-to-components-diagram)

| Tier | Component | Responsibility |
|---|---|---|
| Client Tier | UI Views and Navigation | Renders the dashboard, check-in screen, and active tool views. |
| Client Tier | Emotion ViewModels | Holds screen state, listens to UI clicks, and communicates with domain logic. |
| Logic Tier | Tool Execution Engine | Runs the active coping exercise through the Strategy interface. |
| Logic Tier | Tool Factory | Creates the concrete tool objects and connects their needed hardware. |
| Logic Tier | CAS Inference Engine | Checks the selected emotion, tags, and time of day to suggest the best tool. |
| Data Tier | Emotion Repository | Acts as the single local access point for all check-in and tool history. |
| Data Tier | Room Database and DAOs | Executes data operations on the encrypted local SQLite database. |