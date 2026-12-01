# CampMap.

## PRODUCT REQUIREMENTS DOCUMENT (PRD)

**Version:** 1.0\
**Product Stage:** Initial Development\
**Initial Deployment:** Babcock University\
**Platform:** iOS (initial release)\
**Product Category:** Offline-first Campus Navigation & Simulation Game

------------------------------------------------------------------------

# 1. PRODUCT OVERVIEW

### 1.1 Product Description

CampMap is an offline-first, gamified campus navigation application
designed as an interactive, pixel-art representation of real university
campuses.

The application combines real-world GPS navigation with a retro,
simulation-game experience. Users are represented by customizable
avatars that move through a virtual representation of their physical
campus in real time.

The application is designed to function primarily offline through
downloadable campus maps and locally stored navigation data, while
utilizing internet connectivity for features requiring live information
and synchronization.

### 1.2 Product Vision

A real-life campus navigation simulation game that happens to be a
navigation system.

**Product selling points:**

-   Offline-first functionality.
-   Gamified real-world navigation.
-   Interactive pixel-art campus environments.
-   Real-time avatar movement and location tracking.
-   Integrated daily destination planning.
-   Campus activity and crowd estimation.

### 1.3 Product Experience

The application will feature a retro, pixel-art aesthetic inspired by
classic handheld simulation games.

Users interact with the application through an in-game phone interface
containing different functional applications.

These include:

-   **Building Search:** Search and discover campus buildings and
    facilities.
-   **Daily Destination Planner:** Optimize the user's journey by organizing               destinations and intermediate stops in the most time-efficient sequence, starting      from their current location.
-   **Avatar Customization:** Personalize the appearance of the user's
    avatar.
-   **Settings:** Manage application preferences and features, including
    crowd estimation.
-   **Navigation:** View routes, estimated travel times and live
    positioning.

The virtual campus will incorporate environmental elements such as day
and night transitions based on the actual time of day.

------------------------------------------------------------------------

# 2. PROBLEM STATEMENT

University campuses can be difficult to navigate, particularly for new
students, visitors and individuals unfamiliar with campus layouts.

Traditional navigation applications may not provide detailed
campus-specific information or a sufficiently engaging experience for
exploring university environments.

Additionally, unreliable internet connectivity can make accessing maps
and navigating unfamiliar locations difficult.

CampMap addresses these challenges by providing:

-   An interactive digital representation of university campuses.
-   Offline access to downloaded campus maps.
-   Campus-specific navigation and location discovery.
-   Real-time GPS-based avatar positioning.
-   A gamified approach to everyday navigation.
-   Daily destination planning and travel-time estimation.

------------------------------------------------------------------------

# 3. BUSINESS OBJECTIVES

-   Develop a distinctive campus navigation experience that combines
    gaming and practical functionality.
-   Establish CampMap as an engaging alternative to conventional campus
    navigation applications.
-   Provide reliable campus navigation despite inconsistent internet
    connectivity.
-   Encourage regular application usage through gamification and
    personalization.
-   Establish a scalable foundation for expansion into other university
    campuses.
-   Develop an architecture that supports future Android availability
    and additional campus integrations.

------------------------------------------------------------------------

# 4. TARGET USERS

### 4.1 Primary Users

**University Students**

-   Students unfamiliar with campus locations.
-   Students navigating between lecture halls, hostels and other
    facilities.
-   Students who need to organize daily destinations.
-   Students who experience unreliable internet connectivity.

### 4.2 Secondary Users

**Campus Visitors**

-   Parents and guardians.
-   Prospective students.
-   Event attendees.
-   Individuals visiting unfamiliar campus facilities.

### 4.3 User Categories

The application will initially distinguish between two user categories:

-   **Student:** A university-affiliated user who can access
    student-specific functionality where applicable.
-   **Visitor:** A user who can access general campus navigation without
    student authentication.

------------------------------------------------------------------------

# 5. STAKEHOLDERS

-   **Product Owner:** Defines the product vision, objectives and
    priorities.
-   **Development Team:** Responsible for application development and
    technical implementation.
-   **UI/UX and Game Designers:** Responsible for the interface,
    pixel-art environment and user experience.
-   **University Administration:** Potential source of campus maps,
    building information and institutional verification.
-   **Students:** Primary users and potential contributors to crowd
    estimation.
-   **Visitors:** Secondary users of campus navigation services.

------------------------------------------------------------------------

# 6. USER STORIES

-   As a student, I want to see my avatar move according to my
    real-world location so that I can navigate campus through an
    interactive game environment.
-   As a student, I want to download the entire campus map so that I can
    access it without internet connectivity.
-   As a user, I want to search for buildings and facilities so that I
    can locate unfamiliar destinations.
-   As a user, I want to calculate the shortest and fastest routes
    between destinations so that I can plan my movements.
-   As a student, I want to organize multiple destinations in a daily
    planner so that I can manage my campus activities.
-   As a user, I want to bookmark frequently visited locations so that I
    can access them easily.
-   As a user, I want to customize my avatar so that my in-game
    representation reflects my preferences.
-   As a student, I want to view estimated crowd levels so that I can
    make informed decisions about where and when to go.
-   As a user, I want to access campus maps and basic navigation without
    internet connectivity so that poor network coverage does not
    interrupt my experience.
-   As a visitor, I want a simplified onboarding experience so that I
    can navigate campus without creating a student account.

------------------------------------------------------------------------

# 7. FUNCTIONAL REQUIREMENTS

## 7.1 Onboarding and User Authentication

-   An introductory in-app tutorial will introduce users to CampMap and
    its functionality.
-   Users will be presented with two default tutorial characters based
    on their selected user category.
-   Users will select whether they are students or visitors.
-   Visitors can access general campus navigation without student
    authentication.
-   Students will have the option to sign in using their institutional
    email.
-   Student authentication and role-based access will provide a
    foundation for future student-specific features.
-   Student verification methods, including the possible use of
    matriculation numbers, remain subject to further research.

## 7.2 Interactive Campus Map

-   Display a pixel-art representation of the university campus.
-   Represent real campus locations, buildings, pathways and other
    relevant geographical features.
-   Display the user's avatar at their current GPS location.
-   Support continuous avatar movement based on real-world location
    tracking.
-   Include environmental day and night transitions based on local time.
-   Allow users to explore the campus map and select destinations.

## 7.3 GPS Tracking and Navigation

-   Display the user's current location through their avatar.
-   Support continuous GPS-based location updates.
-   Display navigation routes using a visible dotted-line path.
-   Calculate the shortest and fastest available routes using a routing
    algorithm such as A\*.
-   Display estimated travel times between locations.
-   Allow users to switch their starting location when calculating
    routes.
-   Allow users to select a destination as either a stop or final
    destination.
-   Support multiple destinations within a single navigation plan.
-   Provide offline navigation using downloaded campus maps and locally
    available routing data.

## 7.4 Offline Functionality

-   Allow users to download the complete campus map for offline access.
-   Allow users to view downloaded maps without internet connectivity.
-   Support searching for campus locations within downloaded maps.
-   Support offline route calculation and navigation.
-   Provide estimated travel times using locally available route
    information.
-   Preserve essential map and navigation functionality during network
    interruptions.
-   Synchronize applicable information when internet connectivity
    becomes available.

## 7.5 Daily Destination Planner

-   Provide an in-game application for organizing daily destinations.
-   Allow users to add multiple destinations to a daily itinerary.
-   Allow users to designate destinations as intermediate stops or final
    destinations.
-   Display the estimated travel time to each destination.
-   Allow users to view their planned destinations in an organized list.
-   Support navigation from one destination to another.

## 7.6 Building Search and Discovery

-   Provide an in-game building search application.
-   Allow users to search for campus buildings, facilities and
    locations.
-   Include search filters for categorizing and narrowing down results.
-   Display relevant building information, including descriptions,
    opening hours and available facilities.
-   Include recent search history.
-   Allow users to bookmark frequently visited locations.

## 7.7 Avatar Customization

-   Provide an in-game application for personalizing avatars.
-   Allow users to customize supported avatar appearance options.
-   Display the customized avatar within the interactive campus
    environment.
-   Provide default avatars for initial users.

## 7.8 Crowd Estimation

-   Provide estimated crowd levels for selected campus locations.
-   Allow users to voluntarily opt in to contributing their location as
    an anonymous avatar for crowd estimation.
-   Use aggregated and anonymized location information to estimate
    activity levels.
-   Allow users to enable or disable crowd estimation through the
    in-game settings.
-   Display the availability and freshness of crowd estimates.
-   Synchronize crowd information when internet connectivity is
    available.

## 7.9 In-Game Phone Interface and Settings

-   Provide an interactive in-game phone interface.
-   Display the available in-game applications through the phone
    interface.
-   Include Building Search, Daily Planner, Avatar Customization and
    Settings.
-   Allow users to personalize supported application settings.
-   Provide a toggle for enabling or disabling crowd estimation.
-   Provide access to other supported application preferences.

## 7.10 Feedback and Reporting

-   Allow users to submit feedback about their experience.
-   Allow users to report incorrect building information or campus
    locations.
-   Allow users to report inaccurate navigation routes or other
    map-related issues.

------------------------------------------------------------------------

# 8. NON-FUNCTIONAL REQUIREMENTS

### 8.1 Performance

-   The application should provide responsive map interactions and
    navigation.
-   Avatar movement should update smoothly during active GPS tracking.
-   Search and locally calculated routes should remain responsive
    offline.

### 8.2 Reliability

-   Essential navigation functionality should remain available without
    internet connectivity.
-   The application should handle temporary GPS interruptions and
    network disconnections gracefully.
-   Downloaded campus data should remain accessible until removed or
    updated.

### 8.3 Privacy and Security

-   Location access must require user permission.
-   Crowd estimation participation must be voluntary.
-   Crowd estimation should use aggregated location information rather
    than publicly identifying individual users.
-   Authentication information must be handled securely.
-   Users should be able to control applicable location-sharing
    preferences.

### 8.4 Compatibility

-   Version 1 will prioritize iOS compatibility.
-   Application architecture should consider future Android support.
-   Supported device and operating-system requirements will be
    established during technical planning.

### 8.5 Usability

-   Navigation and application controls should be intuitive.
-   The pixel-art interface should remain easy to understand and
    interact with.
-   First-time users should receive an introductory tutorial.

------------------------------------------------------------------------

# 9. SCOPE AND PRIORITIES

## 9.1 Version 1 Scope

The initial release will focus on a single university campus, Babcock
University.

The following features are included in the Version 1 product scope:

1.  Pixel-art interactive campus environment.
2.  GPS-based avatar positioning and continuous movement.
3.  Campus map download and offline map access.
4.  Offline building search and location discovery.
5.  Shortest and fastest route calculation.
6.  Offline navigation and estimated travel times.
7.  Daily destination planner with multiple stops.
8.  In-game phone interface.
9.  Avatar customization.
10. Building information and search filters.
11. Recent searches and bookmarked locations.
12. Day and night environmental transitions.
13. Crowd estimation with voluntary user participation.
14. Introductory tutorial and visitor/student selection.
15. Feedback and location reporting.

## 9.2 MVP (Minimum Viable Product)

The MVP will prioritize the smallest functional version of CampMap that
demonstrates its primary value: navigating a real university campus
through an offline-first, interactive simulation experience.

**MVP features:**

-   Basic pixel-art representation of Babcock University.
-   Downloadable campus map.
-   Offline map viewing.
-   GPS-based avatar positioning.
-   Basic campus building search.
-   Shortest-route calculation.
-   Offline route calculation and navigation.
-   Estimated travel times.
-   Basic onboarding and visitor access.
-   Basic in-game interface.

------------------------------------------------------------------------

# 10. ACCEPTANCE CRITERIA

The initial product will be considered functionally successful when:

-   Users can successfully complete onboarding as students or visitors.
-   Users can access the interactive campus map.
-   Users can download and reopen the complete campus map without
    internet connectivity.
-   Users can search for available campus locations.
-   Users can view their current GPS position through their avatar.
-   Avatar movement reflects changes in the user's physical location.
-   Users can calculate a route between two available campus locations.
-   Users can view an estimated travel time.
-   Users can navigate using downloaded campus data without an internet
    connection.
-   Users can organize multiple destinations within the daily planner.
-   Users can access the available applications through the in-game
    phone.
-   Users can enable or disable crowd estimation participation.
-   Users can access their bookmarked locations and recent searches.

------------------------------------------------------------------------

# 11. ASSUMPTIONS AND OPEN QUESTIONS

The following decisions require further research or stakeholder
clarification before implementation:

### Platform and Development

-   Will Version 1 be developed exclusively for iOS, with Android
    support introduced later?
-   Which development framework will best support the desired
    cross-platform architecture?
-   What are the minimum supported device and operating-system
    requirements?

### Mapping and Navigation

-   What mapping technology will be used?
-   How will the actual campus map be obtained and converted into a
    pixel-art representation?
-   What routing data will be required for reliable offline navigation?
-   How will GPS accuracy be handled around buildings and areas with
    poor signal?
-   How will live traffic information be obtained and integrated?

### Authentication

-   Will institutional email verification be sufficient for student
    identification?
-   Is matriculation-number verification necessary?
-   What student-specific features will require authentication?

### Crowd Estimation

-   What minimum number of participating users is needed for meaningful
    estimates?
-   How frequently will location information be synchronized?
-   How will crowd levels be categorized and displayed?
-   How will user privacy be maintained?

### Offline Functionality

-   How large will the downloadable campus map be?
-   How will campus map updates be distributed?
-   Which features will remain available when users are completely
    disconnected?

### Product Experience

-   How much avatar customization will be available initially?
-   Will daily destinations support class schedules or only manually
    entered locations?
-   Will the in-game phone be the primary interface for all application
    functions?
