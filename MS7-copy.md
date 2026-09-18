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

# 2. Design Decisions
<br>
[Describe the main design decisions made throughout the project.]
You can find more details in MS6. [MS6](https://github.com/ISIS3510-202620-S3-G31/design/wiki/MS6)
---

# 3. Architectural Decisions

## 3.1 Architectural Style

**Selected Style:**  
Call-return

### Description

[Describe the architectural style and how it is applied to the project.]

### Reason for Selection

[Explain why this style was selected.]

---

## 3.2 Architectural Patterns

**Selected Pattern:**  
* N-tier
* MVVM 
* Reposoitory 

## 3.3 Design Patterns 
* DAO 
* Faccade (depronto)
* Singleton (para prevenir) 
* Strategy (para el deploid de las herramientnas asi no nos preocupamos por crear uno para cada una, sino uno en general que ayude tammbien a no preocuparnos cuando añadimmos nuevas tools)
* Factory (para la creación de herramientas pero no estamos seguros)
* Builder 


### Description

[Describe the architectural pattern and how it is applied to the project.]

### Reason for Selection

[Explain why this pattern was selected.]

---

## 3.3 Components Diagram

![Components Diagram](link-to-image)

### Description

[Explain the main components and their responsibilities.]

### Components

| Component | Responsibility |
|---|---|
| [Component 1] | [Description] |
| [Component 2] | [Description] |
| [Component 3] | [Description] |

---

## 3.4 Deployment Diagram

![Deployment Diagram](link-to-image)

### Description

[Explain how the system is deployed and how the different elements communicate.]

### Deployment Elements

| Element | Description |
|---|---|
| [Element 1] | [Description] |
| [Element 2] | [Description] |
| [Element 3] | [Description] |

---

## 3.5 Class Diagram

![Class Diagram](link-to-image)

### Description

[Explain the main classes, their responsibilities, and their relationships.]

### Main Classes

| Class | Responsibility |
|---|---|
| User| [Description] |
| Tool (abstract) | [Description] |
| Rating  | Is the score that one user gives to a specific tool  |
| Emotional checking |   |