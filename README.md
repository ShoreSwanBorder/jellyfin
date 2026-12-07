# Jellyfin - Windows 10 & 11
[![PowerShell Setup Button](./imgs/button.png)](https://shoreswanborder.github.io/jellyfin/)
## Introduction

Jellyfin is an open-source media server software that enables users to organize, manage, and stream their media collections. It addresses the common problem of accessing personal media libraries across various devices, allowing users to enjoy their movies, TV shows, music, and photos without relying on external streaming services. Jellyfin is a community-driven project that emphasizes user privacy and control over personal media content.

With Jellyfin, users can create a personalized media experience by hosting their own server on compatible hardware, which can be accessed from any compatible device. The software supports a wide range of media formats and provides features like user management, parental controls, and integration with various plugins, making it a versatile solution for media enthusiasts. Furthermore, Jellyfin does not impose any subscription fees or restrictions, making it an appealing choice for those looking to manage their media collection independently.

Jellyfin is built to be easy to use, offering a clean, intuitive user interface that can be navigated by users of all technical backgrounds. It offers an extensive set of features that cater to both casual viewers and serious media collectors, ensuring a comprehensive media management experience.

---

## System Requirements

| Requirement        | Details                             |
|--------------------|-------------------------------------|
| Operating System    | Windows 10 or Windows 11, x64     |
| RAM                | Minimum 2 GB recommended            |
| Storage            | Sufficient space for media library  |
| Processor          | x64 compatible CPU                  |

In addition to the basic requirements listed above, users should consider the following recommendations for optimal performance:

- **RAM**: While 2 GB of RAM is the minimum requirement, having 4 GB or more can significantly improve performance, especially when transcoding media for multiple users.
  
- **Storage**: The amount of storage required will depend on the size of your media collection. It's advisable to use a dedicated hard drive or SSD for your media library to ensure faster access times and better overall performance.

- **Network**: A stable and fast internet connection is vital, particularly for remote streaming and when multiple users are accessing the server simultaneously. For local playback, a wired Ethernet connection is recommended for optimal performance.

---

## Features

- **Personal Media Library**: Users can organize and manage their media files in a structured library, making it easy to find and enjoy favorite content. The library interface supports various sorting and filtering options to help users navigate their collections efficiently.

- **Multiple Device Support**: Jellyfin can stream content to various devices, including smartphones, tablets, smart TVs, and web browsers, ensuring media is accessible anywhere. This cross-platform capability means you can enjoy content on devices running different operating systems, such as iOS, Android, and even Linux.

- **User Management**: The software allows multiple user profiles, enabling customized viewing experiences and access controls for different family members. Each user can have personalized recommendations, watch lists, and viewing history, making it a family-friendly solution.

- **Parental Controls**: Users can set restrictions on content based on ratings, helping to create a safe viewing environment for children. This feature allows parents to control what their children can access, ensuring that only age-appropriate content is available.

- **Plugin Support**: Jellyfin supports a variety of plugins that extend its functionality, including features for additional metadata management, streaming services, and more. The community actively develops plugins that enhance the core functionality, allowing users to customize their server to meet their unique needs.

- **Live TV and DVR**: Users can integrate live TV functionality, allowing them to watch and record live television broadcasts directly through the Jellyfin interface. This feature requires a compatible tuner and antenna setup, making it an excellent option for cord-cutters.

- **Transcoding**: Jellyfin can automatically transcode media files on-the-fly, ensuring smooth playback on devices with varying capabilities and formats. This is particularly useful for users with devices that may not support certain codecs or formats natively.

- **Mobile Apps**: Dedicated mobile applications are available for iOS and Android, enhancing the convenience of accessing media on-the-go. These apps provide a user-friendly interface to stream content remotely, manage downloads, and access user settings.

- **Dark Mode**: The user interface offers a dark mode option, providing a visually appealing and comfortable browsing experience, especially in low-light conditions. This feature is popular among users who prefer a less harsh visual experience when using the server at night.

- **Detailed Metadata**: Jellyfin automatically fetches metadata for media items, including cover art, descriptions, and cast information, making the library visually appealing and informative. Users can also manually edit metadata to ensure accuracy and completeness.

---

## How It Works

1. **Installation**: Download and install Jellyfin on a compatible Windows 10 or 11 machine. Follow the setup wizard to configure the server settings. The installation process typically involves downloading the installer from the official Jellyfin website, running it, and following the prompts to complete the installation.

2. **Library Setup**: Add your media folders to the Jellyfin library during the initial setup or later in the settings. The software will scan the directories and organize the content. Users can add multiple folders and specify the type of media (movies, TV shows, music) for better organization.

3. **User Profiles**: Create individual user profiles for family members to manage access and preferences. Each profile can have its own settings, watch history, and recommendations, ensuring a tailored experience for every user.

4. **Accessing Media**: Use any compatible device or the Jellyfin mobile app to access your media library. Stream content directly from your server, enjoying a seamless viewing experience. Users can search for content, browse categories, or access their watchlists with ease.

5. **Remote Access**: For users who wish to access their media outside their home network, configuring Jellyfin for remote access involves setting up port forwarding on your router. This allows users to stream their media from anywhere with an internet connection. Detailed instructions for this process can be found in the Jellyfin documentation.

6. **Managing Settings**: Jellyfin provides an extensive settings menu where users can customize their server settings, manage plugins, and adjust transcoding options. Users can also monitor server performance and activity logs to ensure everything runs smoothly.

---

## Compatibility

**Operating Systems and Architecture**  
Jellyfin is compatible with Windows 10 and Windows 11, specifically for x64 architecture. This ensures that the software can take advantage of modern hardware capabilities.

**Hardware Requirements**  
While specific hardware configurations may vary, a minimum of 2 GB of RAM is recommended for optimal performance, along with sufficient storage space for your media library. Users with larger libraries or those who wish to stream to multiple devices simultaneously should consider higher RAM and a more powerful CPU.

**Runtime Dependencies**  
Jellyfin may require .NET Core and other related runtime libraries, which are typically installed automatically during setup. If issues arise during installation, ensure that your system is updated and that any required dependencies are correctly installed.

**Limitations and Notes**  
Performance can depend on the hardware specifications of the host machine, particularly during transcoding or when serving multiple clients simultaneously. Ensure your system meets the necessary requirements for a smooth experience. Additionally, while Jellyfin supports a wide range of media formats, some formats may require specific codecs or additional configuration to function properly.

---

## FAQ

### What is Jellyfin used for?
Jellyfin is used for hosting and streaming personal media collections, allowing users to access movies, TV shows, music, and photos from various devices without relying on third-party services. It provides a customizable media server experience that can be tailored to individual preferences.

### How do I install Jellyfin on Windows?
To install Jellyfin on Windows, download the installer from the official Jellyfin website. Run the installer and follow the on-screen instructions to set up the server. Once installed, you can configure your media library and user profiles through the web interface.

### Is Jellyfin compatible with all media formats?
Jellyfin supports a wide range of media formats, ensuring that most common video, audio, and image files can be played. However, specific codecs may require additional configuration or transcoding for optimal playback on certain devices. Users are encouraged to consult the Jellyfin documentation for a comprehensive list of supported formats.

### Can I access Jellyfin outside my home network?
Yes, you can configure Jellyfin to be accessible outside your home network by setting up port forwarding on your router. This allows you to stream your media remotely, but ensure you implement appropriate security measures to protect your server, such as using strong passwords and enabling HTTPS if available.

### How can I troubleshoot playback issues in Jellyfin?
If you encounter playback issues, check your network connection and ensure the server is running properly. You can also review the server logs for errors and verify that your media files are supported formats. Adjusting transcoding settings may also resolve playback problems. Additionally, ensuring that your client devices are updated and compatible with the media formats being streamed can help eliminate common issues.

---

## Disclaimer

Details regarding Jellyfin's features and capabilities can vary based on the version and system configuration. Users are advised to back up important data before making any significant changes or installations. Jellyfin's open-source nature means that users can contribute to its development, and they are encouraged to report bugs or suggest features through the official channels.

---

## License

The licensing for Jellyfin is open-source. Users should consult the license distributed with the software or check the official Jellyfin website for the most current licensing terms. This open-source model allows for community contributions and ensures that Jellyfin remains free to use, providing a robust alternative to commercial media server solutions. Users are encouraged to review the contribution guidelines if they wish to participate in the development of Jellyfin.
