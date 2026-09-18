
## 1. Value Proposition
### 1.1 Base value proposition
For young adults and individuals who want to better recognize, understand, and manage their daily emotions, our application provides a centralized, private emotional toolbox that brings together different coping and reflection exercises in one place. Unlike generic mental health apps that force users into rigid meditation routines or unrealistically assume that people already know how to name their exact emotion upfront, our solution adapts directly to the user's immediate mood, context, and energy level.

The app makes emotional check-ins easy and stress-free. Users do not need to find the perfect label right away; they can log how they feel through quick taps, text, or voice notes, write out their thoughts in a private space without feeling judged, or try situational exercises like the Scream Tank, Tear Collection, Custom Interval Breathing, Body Mapping, or the Achievement Jar. Over time, the app turns everyday interactions into clear self-knowledge, helping users notice recurring patterns in their mood, identify what specific situations trigger certain feelings, and discover which regulation tools actually help them regain balance. We supply the user with the tools and information it needs in order to support their mental health.

### 1.2 Context-aware (CAS) features

---

# 2. Design Decisions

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