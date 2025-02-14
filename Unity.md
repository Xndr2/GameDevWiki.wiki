# Unity - Beginner's Guide

Welcome to the Unity section of the Game Development Beginner's Wiki! This page contains essential resources to help you get started with Unity, one of the most popular game engines.

## Official Documentation
- [Unity Official Documentation](https://docs.unity3d.com/Manual/index.html)
- [Unity Scripting API](https://docs.unity3d.com/ScriptReference/)
- [Unity Learn](https://learn.unity.com/)

## Tutorials & Learning Resources
- **YouTube Channels:**
  - [Brackeys](https://www.youtube.com/c/Brackeys) – Beginner-friendly tutorials on Unity development.
  - [Code Monkey](https://www.youtube.com/c/CodeMonkeyUnity) – Covers programming concepts in Unity.
  - [Jason Weimann](https://www.youtube.com/c/Unity3dCollege) – Advanced Unity programming tutorials.

- **Courses & Guides:**
  - [Unity Learn](https://learn.unity.com/) – Free and paid courses from Unity.
  - [Udemy - Complete C# Unity Game Developer Course](https://www.udemy.com/course/unitycourse/) – Paid course for beginners.

## Common Beginner Questions

### How do I install Unity?
You can install Unity using the [Unity Hub](https://unity.com/download), which allows you to manage different versions of Unity and projects.

---

### What programming language does Unity use?
Unity primarily uses **C#**. If you're new to C#, check out [Unity Learn "Create with code"](https://learn.unity.com/course/create-with-code) for a beginner-friendly introduction.

---

### What are GameObjects and Components?
- **GameObjects** are the building blocks of Unity scenes (e.g., characters, lights, cameras).
- **Components** are scripts or behaviors attached to GameObjects (e.g., Rigidbody for physics, Collider for collision detection).

---

### How do I fix common errors in Unity?
🔹 **NullReferenceException** – Happens when trying to access an object that hasn’t been initialized.  
Check if the object is assigned in the Inspector and use `if (myObject != null)` before accessing it.

🔹 **MissingReferenceException** – Occurs when a referenced object has been deleted but is still being used in a script.  
Ensure the reference is properly assigned or check if the object exists before using it.

🔹 **Compilation Errors** – Unity will show errors in the **Console window**.  
Double-click the error to find the problematic script and check for typos or missing semicolons.

---

### How do I make my first game?
1. **Start with a tutorial** – Try Unity's beginner-friendly [Microgame Tutorials](https://learn.unity.com/) to build something small.
2. **Follow a structured learning path** – Channels like [Brackeys](https://www.youtube.com/c/Brackeys) or [Code Monkey](https://www.youtube.com/c/CodeMonkeyUnity) offer great beginner guides.
3. **Practice with small projects** – Don't start with an MMO! Build simple games like a **Pong clone**, **Flappy Bird**, or **Top-down shooter**.
4. **Read official Unity documentation** – Understanding Unity's built-in tools is key to improving.

---

### How do I optimize my game?
- **Reduce Draw Calls** – Combine objects using static batching.
- **Optimize Textures** – Use compressed texture formats.
- **Use Object Pooling** – Reuse objects instead of constantly instantiating and destroying them.
- **Limit Physics Calculations** – Disable unnecessary Rigidbody calculations when not needed.

---

### **Tip:** Game development takes time! Keep learning, start small, and don't be afraid to experiment.

---

## Free & Paid Assets
- **Free Assets:**
  - [Unity Asset Store](https://assetstore.unity.com/?price=0-0&rating=4&orderBy=3) - Free Assets
  - [Kenney Assets](https://kenney.nl/assets) – Free game assets including sprites, models, and UI elements.
  - [OpenGameArt](https://opengameart.org/) – Free sprites, textures, and models.

- **Paid Assets:**
  - [Unity Asset Store](https://assetstore.unity.com/) – Large collection of high-quality paid assets.
  - [Polygon (Synty Studios)](https://syntystudios.com/) – Stylized 3D assets.

## Community & Support
- [Unity Forums](https://forum.unity.com/) – Official discussion forums.
- [Unity Discord Server](https://discord.gg/unity) – Community support and live discussions.
- [r/Unity3D on Reddit](https://www.reddit.com/r/Unity3D/) – Community discussions and troubleshooting.

---

This page is a work in progress! If you have additional resources or suggestions, feel free to contribute.