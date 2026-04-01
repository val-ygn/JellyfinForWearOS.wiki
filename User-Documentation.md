# User's Documentation

# PART 1: Main Information (General Public)

This section is designed to present the project in a clear and accessible way for everyone.

## 1.1 Introduction to the Concept

Jellyfin for WearOS is an innovative solution for Jellyfin media server users who own a smartwatch running WearOS (version 3.0 and above). Today, our watches have become independent companions. The goal of this application is to free the user from the need to carry their smartphone to enjoy their personal library of music and audiobooks.

## 1.2 Key Features

The app does more than just play sound; it offers a complete experience tailored for the wrist:

Total Freedom (Streaming & Offline): Whether you are connected to your home Wi-Fi or in the middle of a forest without a signal, your music remains accessible. The "Download" mode allows you to store your favorite tracks directly in the watch's memory.

Audiobook Specialization: Unlike standard music players, this app remembers exactly where you left off in your audiobook, allowing you to resume listening instantly.

Simplified Ecosystem: Thanks to the smartphone companion app, the initial setup—which is often a nightmare on a watch (typing URLs, passwords)—becomes child's play.

## 1.3 Daily User Experience

Imagine your routine:

The Morning: You open the app on your watch. With a quick glance at the "Tile" on your watch face, you see your recommended albums.

During Exercise: You leave your phone at home. Your Bluetooth headphones are connected directly to your watch. You launch your "Running" playlist, downloaded the night before.

The Evening: You resume your audiobook. With a simple gesture on the screen, you can skip back 30 seconds to replay an important passage.

## 1.4 Why is this app necessary?

Currently, there are very few high-quality options for accessing a Jellyfin server on WearOS. This project fills a technological gap by offering a modern, dark interface (to save battery on OLED screens) that is intuitive and respects the Jellyfin visual identity while being optimized for small circular screens.

# PART 2: Detailed Information (Technical)

This section details the technological choices and internal architecture for development.

## 2.1 Software Architecture and Environment

Development is based on the latest standards of the Android Wearable ecosystem:

Operating System: Minimum WearOS 3.0 (API 30+).

Language: Kotlin, chosen for its safety and conciseness.

Graphical Interface: Jetpack Compose for Wear OS. This framework allows for the creation of reactive interfaces that adapt perfectly to round screens using components like ScalingLazyColumn.

Audio Management: The implementation of Media3 with ExoPlayer ensures compatibility with many formats (MP3, FLAC, OGG, OPUS) and smooth adaptive streaming management.

## 2.2 Configuration and Linking System (Onboarding)

The major challenge is authentication. We use two methods:

Proximity Communication: The Wearable Data Layer API allows for message exchange between the phone and the watch. The phone, already connected to the Jellyfin server, securely transmits the server address and the AccessToken.

Token System (Fallback): If the Bluetooth link fails, the watch generates a unique 6-digit code. The user enters this code into the smartphone app to validate pairing via Jellyfin's discovery services.

## 2.3 Advanced Media and Storage Management

Data Persistence: A local Room database stores metadata for downloaded files (titles, artists, file paths, playback progress).

Caching Strategy: For streaming, a circular cache is used to pre-load the next few minutes of audio, preventing micro-stutters during transitions between Wi-Fi or 4G antennas.

Storage Optimization: The user can set a storage limit (e.g., 2 GB). The app offers intelligent cleanup, prioritizing the deletion of files already listened to (especially for audiobooks).

## 2.4 Navigation and System Integration

The interface is structured into several layers for optimal execution speed:

Hierarchical Navigation: Home > Library > Artist > Album > Player.

Touch Interaction: Use of swipe gestures to switch between the tracklist and the playback control menu.

Hardware Support: Integration of the rotary crown (Rotary Input) for smooth list scrolling and precise volume control.

Tiles: Developed with the Tiles API library, these allow actions to be launched without opening the full app, reducing CPU consumption.

## 2.5 Development Challenges to Address

Power Saving: Limiting processor wake-ups during downloads. Using WorkManager to schedule heavy tasks while the device is charging.

Bluetooth Management: Ensuring stable and automatic reconnection of headphones without interrupting playback. Managing audio priorities to avoid saturating Bluetooth bandwidth.

Synchronization: Updating playback progress on the Jellyfin server as soon as the watch regains an internet connection, while managing version conflicts if the media was listened to on another device in the meantime.

