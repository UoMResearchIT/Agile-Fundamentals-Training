# 🏙️ City Neighbourhood Prototyping in Lego/Minecraft – Product Vision & Product Owner's (P.O.) Guide

> **NOTE**  
> This guide is not a checklist and not a script.
> It is **for the P.O. only** and **should NOT be shared directly with participants**.

::::::::::::::::::::::::::::::::::::: callout 

## Important Note for P.O.

The course facilitators will clarify that:

- Lego/Minecraft is used as it is a good medium for making prototypes: It is easy to manipulate and update in short sprints.
- The developers are LEGO/MINECRAFT DEVELOPERS, and NOT software developers.
- The city prototype building is ONLY A GAME, there is no need to know about urban planning, or think about building regulations, or any other details that the Product Owner does not mention.
- The participants should suspend any knowledge they do have of City / Urban planning or similar and remember that building/adjusting the prototype is just a game, to teach Agile and Scrum methods.

As the P.O. you are free to:

* Bring new ideas
* Introduce new features
* Change priorities
* Decide what belongs in the MVP

You do **not** need to implement everything described here.

- Use this guide as inspiration and a starting point.
- If you want to be creative, experiment, or try a different approach: **do it**.
- If you are unsure what to do next, this guide provides examples you can follow.
- Do not provide all the information to participants at once. Allow them to ask questions and discover the product gradually, so they learn how to explore and understand a product through inquiry, just like in the real world.

:::::::::::::::::::::::::::::::::::::



## 1. Product Vision (A City Neighbourhood Prototype)

### Vision Statement

> UrbanBuild PLC wants to develop a structured Lego/Minecraft city neighbourhood prototype that allows a City Planner to explore, review and refine a proposed neighbourhood design before further development takes place.

> The prototype should help create a well-organised, connected neighbourhood that considers the needs of citizens and local businesses.

> The product will be developed incrementally in short sprints, allowing the team to review progress, gather feedback and adapt the design.

### Problem Statement

Planning a new neighbourhood requires decisions about where homes, services, commercial areas and roads should be located and how they connect to one another. Poorly considered layouts can result in uneven distribution of facilities, inconvenient access to essential services and inefficient road networks.

UrbanBuild PLC wants to explore and review the proposed neighbourhood design before real-life construction takes place. A simple, visual and easily changeable prototype will allow the City Planner to explore different layouts, identify issues and refine the design through short development cycles and stakeholder feedback.


## 2. Personas/Users and Stakeholders


> **Note for PO:** Do not explicitly tell participants who the persona and stakeholders are. Encourage them to identify this themselves by asking questions about who will use the product, who has needs or interests in the product, and who will provide feedback etc.


| Role                                     | Description                                                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **City Planner — Persona**               | Works for UrbanBuild PLC and uses the prototype to plan, explore, review and refine the neighbourhood design. |
| **Citizens — Stakeholders**              | Represent the needs and perspectives of people who will live in the neighbourhood.                            |
| **Local Business Owners — Stakeholders** | Represent the needs and perspectives of businesses that will operate in the neighbourhood.                    |

The **Product Owner** is a Scrum role responsible for maximising product value and managing the Product Backlog. The Product Owner works with the City Planner and stakeholders to understand product needs and feedback.

The **City Planner is the user/persona of the prototype**, so user stories are written from the City Planner's perspective.

Citizens and Local Business Owners are **stakeholders rather than additional personas**. Their needs inform the requirements for the prototype but do not need to be represented as separate user stories.



---

## 3. Core City Rules

### Zoning Rules
- Zones must be clearly defined using baseplates or boundary bricks
- No zone may be isolated
- All zones must connect to at least one other zone

### Road Rules
- Main roads must be **visibly wider** than internal roads
- Each zone must connect to a road
- The neighbourhood must connect to **at least one main city road**
- Dead-end zones are not allowed

### Housing Rules
- All houses within a zone must be **identical**
- Each residential zone must contain the **same number of houses**

### School Rules
- **One school serves exactly two residential zones**
- Schools must be placed **between** the two zones they serve
- No residential zone may exist without school access

### Commercial Rules
- Shops must be placed along **main roads**
- Shops must be grouped into commercial areas
- Shops may not be placed inside residential-only zones
- All shops must directly touch a road

### Civic Amenities Rules
- **Parks, Hospitals, and Banks** must be placed to ensure accessibility for all residential zones
- Each residential zone must have access to **at least one of each amenity**
- The **City Planner** is responsible for placement; **the Citizen** uses and interacts with amenities
- Amenities must be visually distinguishable (for example Lego/Minecraft baseplates, markers, or special builds)
- All amenities of the same type must follow a uniform design and occupy an equal footprint, ensuring fairness, visual consistency, and easy recognition across the neighbourhood. For example: all parks use the same baseplate size and layout, all hospitals follow the same building model, and all banks use an identical structure. No amenity of the same type may be larger, more detailed, or visually dominant than another


---
# User Story Map

## Activity 1 — Plan the Neighbourhood

### Epic 1.1 — Define Residential Areas

| ID    | User Story                                                                                                                                                       | Acceptance Criteria                                                                                                                                                                                                                                                                   | Type                |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| 1.1.1 | **Define Residential Areas** — As a City Planner, I want to define four residential areas so that the neighbourhood has clearly identified locations for housing. | • Four residential areas are clearly defined.<br>• Each area has a visible boundary.<br>• All areas have space for housing.<br>• All areas can be connected to the road network.<br>• The Four areas are positioned so that required community services can be located to serve all. | Planning/Definition |

### Epic 1.2 — Define Commercial Space

| ID    | User Story                                                                                                                                           | Acceptance Criteria                                                                                                                                                                                                                | Type                |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| 1.2.1 | **Define Commercial Area** — As a City Planner, I want to define a commercial area so that the neighbourhood has a suitable location for businesses. | • One clearly defined commercial area exists.<br>• It is separate from residential-only areas.<br>• It can be connected to the main neighbourhood road.<br>• Its location allows businesses to be accessible to the neighbourhood. | Planning/Definition |

### Epic 1.3 — Define Community Services

| ID    | User Story                                                                                                                                                      | Acceptance Criteria                                                                                                                                                                                                                                                                                                                                        | Type                |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| 1.3.1 | **Define Service Areas** — As a City Planner, I want to identify suitable locations for community services so that residents can access the services they need. | • Suitable locations are identified for the school, park, hospital and bank.<br>• The school location is between the two residential areas.<br>• Service locations allow access from both residential areas.<br>• Service locations can be connected to the road network.<br>• Locations do not conflict with the defined residential or commercial areas. | Planning/Definition |

---

# Activity 2 — Connect the Neighbourhood

## Epic 2.1 — Connect to the Existing City

| ID    | User Story                                                                                                                                                                 | Acceptance Criteria                                                                                                                                                                                                                                         | Type        |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 2.1.1 | **Create Neighbourhood Entrance** — As a City Planner, I want to connect the neighbourhood to the existing city road so that people can enter and leave the neighbourhood. | • The neighbourhood has a clearly identifiable entrance.<br>• The entrance directly connects to the existing city road.<br>• The entrance provides access to the neighbourhood road network.<br>• The neighbourhood is not isolated from the existing city. | Development |

## Epic 2.2 — Build the Road Network

| ID    | User Story                                                                                                                                                                                | Acceptance Criteria                                                                                                                                                                                                            | Type        |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------- |
| 2.2.1 | **Build Main Neighbourhood Road** — As a City Planner, I want to build a main neighbourhood road from the entrance so that people can travel through the neighbourhood.                   | • The road begins at the neighbourhood entrance.<br>• It provides a route towards the main neighbourhood areas.<br>• It is visibly wider than internal roads.<br>• Internal roads can connect to it.                           | Development |
| 2.2.2 | **Build Internal Roads** — As a City Planner, I want to build internal roads connecting the neighbourhood areas to the main road so that people can reach homes, services and businesses. | • Internal roads connect to the main neighbourhood road.<br>• Both residential areas are connected.<br>• Community services are connected.<br>• The commercial area is connected.<br>• No main neighbourhood area is isolated. | Development |

---

# Activity 3 — Build Residential Areas

## Epic 3.1 — Provide Housing

| ID    | User Story                                                                                                                  | Acceptance Criteria                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Type        |
| ----- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 3.1.1 | **Add Homes** — As a City Planner, I want to add homes to the residential areas so that the neighbourhood provides housing. | • Each residential area has **8 homes**.<br>• All 8 homes in each residential area are placed within its defined residential boundary.<br>• All homes within the same residential area use the **same colour** (e.g. all homes in Residential Area 1 are yellow).<br>• All homes within the same residential area have the **same number of floors**.<br>• All homes use the **same basic design**.<br>• All homes are connected to the neighbourhood road network. | Development |


## Epic 3.2 — Maintain Housing Consistency

| ID    | User Story                                                                                                                                                                      | Acceptance Criteria                                                                                                                                                                                                                                           | Type                |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| 3.2.1 | **Keep Housing Consistent** — As a City Planner, I want the residential areas to have consistent housing so that the neighbourhood provides an organised distribution of homes. | • Homes in both residential areas use the same basic housing design.<br>• Both residential areas contain the required number of homes.<br>• Housing is distributed within the defined areas.<br>• The final arrangement is visually consistent and organised. | Quality/Consistency |

---

# Activity 4 — Provide Community Services

## Epic 4.1 — Provide Education Services

| ID    | User Story                                                                                                                                             | Acceptance Criteria                                                                                                                                                                                                                                                                                            | Type        |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 4.1.1 | **Place Schools** — As a City Planner, I want to provide schools that serve the residential areas so that residents have access to education services. | • **Two schools** are provided.<br>• Each school serves **two residential areas**.<br>• Each of the four residential areas has a connected route to a school.<br>• Each school is connected to the road network.<br>• The two schools are positioned so that the residential areas they serve can access them. | Development |

## Epic 4.2 — Provide Community Spaces

| ID    | User Story                                                                                                                                                            | Acceptance Criteria                                                                                                                                                                                                                                                 | Type        |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 4.2.1 | **Place Parks** — As a City Planner, I want to provide parks that serve the residential areas so that the neighbourhood includes accessible outdoor community spaces. | • **Two parks** are provided.<br>• Each park serves **two residential areas**.<br>• Each of the four residential areas has a connected route to a park.<br>• Each park is connected to the neighbourhood road network.<br>• The parks are visually distinguishable. | Development |

## Epic 4.3 — Provide Health Services

| ID    | User Story                                                                                                                                                        | Acceptance Criteria                                                                                                                                                                                                                                                       | Type        |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 4.3.1 | **Place Hospitals** — As a City Planner, I want to provide hospitals that serve the residential areas so that residents have access to essential health services. | • **Two hospitals** are provided.<br>• Each hospital serves **two residential areas**.<br>• Each of the four residential areas has a connected route to a hospital.<br>• Each hospital is connected to the road network.<br>• The hospitals are visually distinguishable. | Development |

## Epic 4.4 — Provide Financial Services

| ID    | User Story                                                                                                                                                   | Acceptance Criteria                                                                                                                                                                                                                                   | Type        |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 4.4.1 | **Place Banks** — As a City Planner, I want to provide banks that serve the residential areas so that residents have access to essential financial services. | • **Two banks** are provided.<br>• Each bank serves **two residential areas**.<br>• Each of the four residential areas has a connected route to a bank.<br>• Each bank is connected to the road network.<br>• The banks are visually distinguishable. | Development |


# Activity 5 — Create Commercial Area

## Epic 5.1 — Provide Business Space

| ID    | User Story                                                                                                                                           | Acceptance Criteria                                                                                                                                                                                                            | Type        |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------- |
| 5.1.1 | **Place Shops** — As a City Planner, I want to place shops beside the main neighbourhood road so that the commercial area is visible and accessible. | • Shops are placed within the defined commercial area.<br>• Shops are positioned beside the main neighbourhood road.<br>• Shops are accessible from the road network.<br>• Shops are not placed within residential-only areas. | Development |

## Epic 5.2 — Maintain Commercial Consistency

| ID    | User Story                                                                                                                                             | Acceptance Criteria                                                                                                                                                                                                            | Type                |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------- |
| 5.2.1 | **Keep Shops Consistent** — As a City Planner, I want shops to use a consistent design so that the commercial area is organised and easy to recognise. | • Shops use the same basic design.<br>• Shops are grouped within the commercial area.<br>• Shops are consistently positioned along the main road.<br>• The commercial area is visually distinguishable from residential areas. | Quality/Consistency |


### Activity 6 — Validate the Neighbourhood

#### Epic 6.1 — Assess Infrastructure

| ID    | User Story                                                                                                                                             | Acceptance Criteria                                                                                                                                                                                                                                                                                                             | Type       |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| 6.1.1 | **Check Connectivity** — As a City Planner, I want to check that the neighbourhood is connected so that people can travel between the different areas. | • The neighbourhood connects to the existing city road.<br>• The entrance connects to the main neighbourhood road.<br>• Internal roads connect the main neighbourhood areas.<br>• Residential areas are connected.<br>• Community services are connected.<br>• The commercial area is connected.<br>• No main area is isolated. | Validation |

#### Epic 6.2 — Assess Accessibility

| ID    | User Story                                                                                                                                                           | Acceptance Criteria                                                                                                                                                                                                                                                                               | Type       |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| 6.2.1 | **Check Service Access** — As a City Planner, I want to check that residents can access essential services so that the neighbourhood meets the current requirements. | • Both residential areas have access to the school.<br>• Both residential areas have access to the park.<br>• Both residential areas have access to the hospital.<br>• Both residential areas have access to the bank.<br>• Access is possible through the neighbourhood layout and road network. | Validation |

---

## 5. Rough Visual Layout

                         EXISTING CITY ROAD
========================================================================
                              |
                              v
                       [ NEIGHBOURHOOD ]
                          [ ENTRANCE ]
                              |
                              v
        =================================================================
        |                 MAIN NEIGHBOURHOOD ROAD                       |
        |                                                               |
        |                                                               |
        |   +-----------+   +-----------+   +-----------+   +-----------+
        |   | RESIDENTIAL|   | RESIDENTIAL|   | RESIDENTIAL|   | RESIDENTIAL|
        |   |    AREA 1 |   |    AREA 2 |   |    AREA 3 |   |    AREA 4 |
        |   |  4 HOMES  |   |  4 HOMES  |   |  4 HOMES  |   |  4 HOMES  |
        |   +-----+-----+   +-----+-----+   +-----+-----+   +-----+-----+
        |         |               |               |               |
        |         +-------+-------+               +-------+-------+
        |                 |                               |
        |                 v                               v
        |        +-------------------+           +-------------------+
        |        |    SERVICE HUB 1  |           |    SERVICE HUB 2  |
        |        |                   |           |                   |
        |        | SCHOOL 1          |           | SCHOOL 2          |
        |        | PARK 1            |           | PARK 2            |
        |        | HOSPITAL 1        |           | HOSPITAL 2        |
        |        | BANK 1            |           | BANK 2            |
        |        +---------+---------+           +---------+---------+
        |                  |                               |
        |                  +---------------+---------------+
        |                                  |
        |                                  v
        |                         +-------------------+
        |                         | COMMERCIAL AREA   |
        |                         |  SHOPS / BUSINESS |
        |                         +-------------------+
        |                                  |
        |                                  |
        +----------------------------------+----------------------------+
                                           |
                                           |
                                           v
                              BACK TO MAIN ROAD / EXIT
                                           |
                                           |
        =================================================================
                              MAIN ROAD LOOP
        =================================================================
                                           |
                                           v
                                  EXISTING CITY ROAD



## 5. Release Plan

### MVP – Core Neighbourhood Layout

**Release Goal** (SMART)
Build a fully connected neighbourhood with clearly defined zones, main and internal roads, residential housing, schools, parks, and initial shops along main roads so participants can start exploring basic urban planning and business placement in the first sprint.

* **City Planner:** 1.1.1, 1.1.2, 1.1.3, 1.2.1, 1.2.2, 1.3.1, 1.3.2, 1.3.3, 1.3.4
* **Local Business Owner:** 2.1.1
* **Citizen:** 3.1.1, 3.1.2, 3.2.1, 3.2.4, 3.2.5, 3.2.6

### Release 2 – Standards & Consistency

**Release Goal** (SMART)
Standardize road layouts and zoning rules, optimize school coverage, and organize commercial areas into clusters so every residential zone has fair access to essential civic amenities and shops are visually grouped and separated from homes by the end of the second sprint.

* **City Planner:** 1.2.3
* **Local Business Owner:** 2.1.2, 2.1.3
* **Citizen:** 3.1.3, 3.2.2


### Release 3 – Balanced Expansion

**Release Goal** (SMART)
Finalize the commercial areas by enforcing consistent shop design, road accessibility, and clear commercial boundaries, while maintaining connectivity, housing consistency, and civic accessibility in the final sprint.

* **City Planner:** Any further zone adjustments following same planning rules
* **Local Business Owner:** 2.2.1, 2.2.2, 2.2.3
* **Citizen:** (no additional stories; focus is on maintenance of previous civic access)
