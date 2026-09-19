## 1. Value Proposition
 
### 1.1 Value proposition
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
| DAO | Data Layer | Isolates raw SQLite queries from business logic so database changes do not break domain rules or user interface components. | EmotionCheckInDao and ToolRecordDao define clean database methods using Room annotations to insert check-in records, query weekly mood history for the dashboard, and fetch random positive notes from the Achievement Jar. |

---
For all the following diagrams, you can find them here: [Lucidchart Diagrams](https://lucid.app/lucidchart/75d9d39d-cf3b-4f9b-9520-5378fe915aa6/edit?viewport_loc=-944%2C-2243%2C7314%2C3004%2C0_0&invitationId=inv_15df7c4f-83ad-42df-87f1-84071c5196e3)

## 2.4 Class Diagram


<img width="100%" alt="Arquitectura - Moviles - Digramas de clases (1)" src="https://github.com/user-attachments/assets/c3750864-8c6f-41ae-949d-2d14ba78a014" />

---

## 2.5 Components Diagram

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/42509af5-2e7c-40a8-a51b-bf7459bf169f" />

## 2.6 Deployment Diagram

<img width="100%" alt="Deployment Diagram" src="https://github.com/user-attachments/assets/acb6b2ba-0606-4246-9149-2d15316c8f58" />

# 3. MockUps

Para ver los mockups en Figma, dirijase a: [Mockups - Móviles](https://www.figma.com/design/rRK2PaQHviIX9whD0YEaKL/Mockups---Moviles?node-id=0-1&t=YKG4f4zlJjr8KkCW-1)

### Felipe Gaitan 
<img src="https://github.com/user-attachments/assets/bd7075e3-0fd5-4f3d-bb02-6686767cd985" width="40%" alt="Photo of the day" />

<img src="https://github.com/user-attachments/assets/b127f42d-c300-4872-b1fd-085c0179b2d4" width="40%" alt="Blow it out" />
  

### Laura Avelino 

<img width="40%" alt="Scream Tank" src="https://github.com/user-attachments/assets/47d2efad-8bc3-40b1-960e-60366d23c39e" />
<img width="40%"  alt="Body mapping" src="https://github.com/user-attachments/assets/7acd762c-3e65-4f44-9832-5ef04dbf2baf" />

### Laura Martinez
I designed the mockups for Emotional Detective and Tear Collection, creating guided flows where users can investigate situational triggers behind their current mood through sequential clues, as well as privately log crying episodes inside a digital jar to track emotional relief and practice self-compassion.
<img width="100%" alt="Emotion Detective" src="https://github.com/user-attachments/assets/858e3ba2-080a-431a-9749-aeaf9deba765" />
<img width="100%" alt="Tear Collection" src="https://github.com/user-attachments/assets/8d9d9b23-e4cf-4e99-9c76-95af845d25c9" />

### David Forero
<img width="100%" alt="Tool Hub, Achievement Jar and Custom Breathing" src="https://github.com/user-attachments/assets/ea51c0f1-e326-4655-96fe-e450d73b092d" />

### Yefran Cespedes
<img width="509" height="489" alt="image" src="https://github.com/user-attachments/assets/dcfd7093-8ca0-42da-8b5d-349cc22de48d" />


### Gabriel Guevara
<img width="100%" alt="Alphabetization" src="https://github.com/user-attachments/assets/bd538873-9ce7-42d5-a17b-fe6abc324399" />

<img width="80%" alt="Muscle Relaxation" src="https://github.com/user-attachments/assets/0023c1c5-e191-4dc9-ad19-b20260d8ea27" />



# 4. Native Prototypes

Para la implementación de los prototipos nativos, trabajamos de manera respectiva en cada uno de los frontends. Cabe aclarar que, si bien en la fase de diseño se generaron 2 mockups por cada miembro del equipo, para la implementación nativa nos repartimos equitativamente entre los subgrupos de Kotlin y Flutter con el objetivo de desarrollar exactamente lo mismo en ambas plataformas. 

De esta manera, en ambos repositorios se dejó lista la pantalla principal de herramientas (Tool Hub) junto con las siguientes *tools*:
- Custom Breathing
- Scream Tank
- Photo of the Day
- Emotional Detective
- Tear Collection

## 4.1. Flutter
[Repositorio Flutter](https://github.com/ISIS3510-202620-S3-G31/frontend-flutter.git)

## 4.2. Kotlin
[Repositorio Kotlin](https://github.com/ISIS3510-202620-S3-G31/frontend-kotlin)
