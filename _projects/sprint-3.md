---
title: "Design Sprint 3: Relaxing Virtual Wonders Museum"
excerpt: "Virtual reality · A calm, gaze-controlled museum walk through the seven wonders of the world"
order: 3
header:
  teaser: https://miro.medium.com/v2/resize:fit:1400/1*_M7frCT0FlB80TFkV5jmYA.png
  overlay_image: https://miro.medium.com/v2/resize:fit:1400/1*hie31WNs6F3BLXVRZxeOaA.png
  overlay_filter: 0.55
---

**Team:** Shannon Hendrick, Melissa Mugengano, Jeremiah Duarte · **Modality:** Mobile VR (Google Cardboard) · **Tools:** A-Frame, GitHub

**Try it:** [Live museum](https://shhendrick-design-sprint-3.netlify.app/) · [Demo video](https://drive.google.com/file/d/1FGf55I-ASKcBXwMmPXAZu86pN0IcZBgy/view?usp=share_link) · [GitHub repo](https://github.com/Hello2006-debug/Design-sprint-3)

![The virtual museum](https://miro.medium.com/v2/resize:fit:1400/1*hie31WNs6F3BLXVRZxeOaA.png)
*The virtual museum.*

## Summary

In this project we created a virtual space to simulate a museum walkthrough of the seven wonders through a meditative perspective. We intended to reach people who wish to experience the seven wonders through a peaceful eye. Methods such as calming voices, meditative exercises paired with a looping slideshow, and a simple floor plan were used to assist in achieving this goal. Once tested, users felt immersed and inclined to explore and follow along with the meditative practices.

## Brainstorming and Ideas

![Brainstorming ideas](https://miro.medium.com/v2/resize:fit:1400/1*nzmgwvuAOvaaZFXjUNtyng.png)
*Our brainstorming ideas.*

- **A Forest That Listens:** A reactive virtual forest environment. It felt ambient and responsive. What was exciting was having an interactive concept that reacted to audio or the environment. The real reason we didn’t pursue it was the complex listening setup and sound input requirements.
- **Hurricane Simulation:** A dynamic simulation of a hurricane. It felt intense and high-energy. What was exciting was creating a high-impact, dramatic virtual experience. The real reason we didn’t pursue it was the high intensity, fast movement, and potential for nausea/motion sickness.
- **Walking Through the 7 Wonders:** A virtual tour covering all seven wonders of the world using blink or location switching. It felt like a massive global journey. What was exciting was providing full coverage of all seven landmarks. The real reason we didn’t pursue it was that switching locations and managing assets for all seven wonders exceeded our technical scope.
- **Mindfulness and the Seven Wonders:** Pausing at each wonder with a specific mindfulness focus (endurance at the Great Wall of China, awe at Petra, openness at Christ the Redeemer, grounding at Machu Picchu, cycles at Chichen Itza, impermanence at the Colosseum, harmony at the Taj Mahal). It felt deeply calm and introspective. What was exciting was pairing present-moment awareness with iconic places. We did not pursue it as the whole experience because long meditation prompts would take over the facts and split the visitor’s focus. We kept a lighter version of it: a short breathing moment at the end of each narration, tied to what the viewer is looking at.

## How We Decided

We evaluated our concepts using our core rule: finding an idea that **works and looks good** while fitting our project scope. We ruled out the Forest and the Hurricane Simulation because of technical limits, sound input requirements, potential motion sickness, and time constraints. We moved from explicit mindfulness to **learning** because mixing meditation prompts with factual information distracted users; instead, we decided to focus on teaching history while keeping the peaceful atmosphere as our primary design style.

## Design Goal

![Calming image of stones with water in the background](https://miro.medium.com/v2/resize:fit:1400/1*eNqJwoVySaz0DQWTTqq4Gw.png)

We want people to learn about the wonders of the world in a relaxing way. They look around a calm virtual museum, and when they look at a wonder’s frame, gentle narration and a slideshow of that place begin, so they take in the facts without feeling rushed or tested.

How “relaxing” shows up:

- **Narration:** A slow, soft voice with pauses, and short facts instead of long lists.
- **Sound:** Quiet ambient music or room sound in the museum, and soft sounds from each place under the narration.
- **Look:** Warm, dim lighting in the museum, and slideshow photos that fade into each other instead of cutting.
- **Pace:** Nothing happens until the person looks at a frame, so they decide when to learn the next thing.

How we’ll know it worked: we will ask testers whether they felt calmer while moving through the experience, which moment they noticed most, and whether they picked up historical facts without feeling rushed or tested.

## Target Users

People who want to explore and learn about the world’s wonders in a peaceful, unhurried virtual setting without feeling tested or overwhelmed.

## Building

**Tools and why:**

- **A-Frame:** Used for building lightweight, web-based 3D/VR scenes directly in the browser.
- **GitHub:** Used for version control, collaborative code management, and hosting our project online.
- **Google Cardboard:** Used as our accessible hardware viewer so users can experience the museum in mobile VR using head orientation.

**How looking at a frame works:** Phone VR inside Cardboard does not support eye tracking, so the center cursor dot follows head movement. The viewer points their head at a wonder’s frame inside the virtual museum room. Holding gaze on the frame activates a gaze timer (fuse), which triggers soft audio narration and a relaxed slideshow of photos for that location, providing gentle visual and audio feedback.

**Photos and sound:** We sourced equirectangular/360° and high-quality photos from public domain and Creative Commons sources (such as Wikimedia Commons), recorded/selected soft voice narration, and used quiet ambient room audio.

**Team and roles:**

- **Shannon:** Great Wall of China, Petra, Chichen Itza, and Machu Picchu asset gathering, research, and page layout.
- **Melissa:** Taj Mahal and Christ the Redeemer asset gathering, research, page layout, and frame implementation.
- **Jeremiah:** Roman Colosseum asset gathering, research, and page layout.
- **Shared roles:** Development, sound, narration and aesthetic, images and credits, Moodle / blog / video / submission.

**Problems and how we fixed them:**

- *Mobile audio restrictions:* Phone browsers block audio from playing automatically. Fix: planned a “tap to begin” entry step to initialize browser audio playback on mobile devices.
- *Isolating component development:* To build and test individual wonder interactions cleanly without breaking other team members’ code, we temporarily cleared and removed extra frames (e.g., removing the Great Wall frame in Melissa’s index page) to focus on getting a single wonder’s frame, gaze trigger, narration, and slideshow working end-to-end first.

![One of our initial frames in the museum](https://miro.medium.com/v2/resize:fit:1400/1*fsxfF2iKgRn7IG-HBHW7Qg.png)
*One of our initial frames in the museum.*

![Final layout of our design](https://miro.medium.com/v2/resize:fit:1400/1*_M7frCT0FlB80TFkV5jmYA.png)
*Final layout of our design.*

## Testing and Feedback

We were able to test our project through a local webpage server and received feedback from our peers and professor on how best to improve our project. A few positive comments on the design were:

- The pace of the voice was spot on for a meditative practice
- A user experienced a similar project for an actual museum in Germany
- The colors used weren’t distracting and were easy on the eyes

Comments to improve upon were:

- A hover-able audio signifier for when the voiceover begins to play
- A door as an exit for the room
- A predetermined stationary position in front of the painting, something along the lines of a lock-on feature

Although some of these aspects are harder to implement, for instance a set stationary position for each photo, there are others that are more possible such as including a door and a visual cue for any audio features. After receiving this feedback, we worked as a group to implement as many changes as time permitted. We took away the floor boards left over from previous iterations of code and added a trim to the ceiling to make the room feel more decorative. We also gave the ceiling a new color, which separates it from the walls and helps the room feel less flat. We added a circular icon when looking at the picture frame that loads to signify that audio will start to play if you keep your gaze there. Lastly, we added a door to one of the shorter walls to make the museum feel more immersive.

## Final Result and Demo Video

[Watch the demo video](https://drive.google.com/file/d/1FGf55I-ASKcBXwMmPXAZu86pN0IcZBgy/view?usp=share_link){: .btn .btn--info} [Visit the live museum](https://shhendrick-design-sprint-3.netlify.app/){: .btn .btn--info}

Based on all the feedback we gathered, we created a demo video showcasing our final implementation. Viewers can see the changes take effect and walk through what it is like to use the interface.

## What Worked and What Didn’t

Each of our ideas meshed together extremely well. In the beginning we each thought of our own separate interest that we would like to see coded into VR. We thought of a mobility-like project, a relaxing and calming project, and lastly a focus on the seven wonders. Combining these goals together we arrived at a meditative walkthrough of a museum for the seven wonders. Everyone was able to see an aspect of their original idea within the final work.

Including audio that paired the images to a meditative practice worked extremely well. Given that the experience was through a computer, users still reported feeling entranced by the slideshow and audio. One can imagine that if the user’s hands were free and physically followed along with the practice, the immersive experience would increase.

One area of challenge was displaying the VR within the phone perspective. For some reason when moving over to landscape mode on the phone, the user would be set sideways and clipped through the floor of the museum. Facing the time crunch we weren’t able to solve the phone perspective issue in time; however, we did receive applicable feedback from our local webpage server that created a more immersive experience.

## Strengths, Weaknesses, and What’s Next

- **Strengths:** Simple, meditative experience
- **Weaknesses:** Communication of controls and abilities
- **What we’d add with more time:** Visual aids for features within the space, written controls for movement, ability to return to the main home screen

## Conclusion

In all we enjoyed creating a space of our own within virtual reality and hoped that our users were able to see the beauty of a calming space with beautiful monuments around the world. We achieved our goal to teach our users about the seven wonders while practicing relaxing methods. From this experience we have learned how simple visual aids impact user comfort and willingness to explore, and how to better translate the programmers’ thoughts to the user effectively.

## Links and Credits

- **Live museum:** [shhendrick-design-sprint-3.netlify.app](https://shhendrick-design-sprint-3.netlify.app/)
- **GitHub repo:** [Hello2006-debug/Design-sprint-3](https://github.com/Hello2006-debug/Design-sprint-3)
- **Photo and sound credits:** 360 photos and imagery gathered by Shannon (Great Wall of China, Petra, Chichen Itza, Machu Picchu), Melissa (Taj Mahal, Christ the Redeemer), and Jeremiah (Roman Colosseum).

---

[Read the original article on Medium →](https://medium.com/@jeduarte/design-for-another-world-relaxing-virtual-wonders-museum-30930901dab1){: .btn .btn--primary .btn--large}
