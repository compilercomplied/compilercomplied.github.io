+++
title = "Mood Tracker"
description = "A local-first Android journal for recording how you feel and seeing patterns over time."
path = "projects/mood-tracker"
template = "mood-tracker.html"

[extra]
image = "images/mood-tracker.png"
image_size = 192
store_url = "https://play.google.com/store/apps/details?id=dev.gdario.moodtracker.production"
intro = [
    "A case study over a journaling android app. The core tenets of the app focused around providing a reflective space to the user that felt physical.",
    "The infrastructure and delivery was engineered through human first agentic development principles.",
]
initial_concept = '''
The initial concept was drafted from two ideas:

- The app should communicate calmness and ample space.
- The app should not insert itself into what the user tries to accomplish; the user journey is the core of the UX.

From here I created the relationship with the natural environment; clear blue skies for the background and the autumn and winter sunset and sunrise gradients. These primitives cemented the design framework.
'''
framework_intro = [
    "The basis was simplicity and I expanded it as needed. Less primitives meant the design stayed cohesive. I stayed close to WCAG guidance in regards of contrast and spacing and used scientific colour scales such as [viridis](https://bids.github.io/colormap/) and [cividis](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0199239) to make sure the graph heavy parts of the application would be clearly visible. The lightness and tone distance between the colours can be clearly appreciated by using a grayscale filter.",
    "Motion and haptics were an important part of the conventions. I used Andrea diSessa’s concept of [phenomenological primitives (p-prims)](https://interfaces.com/blog/2010/10/what-is-a-p-prim/) to communicate clearly relationships between the elements and the interactions the user has with the app. I validated this by following Apple's Human INterface Guidelines and Google's material design, staying close to shapes, acceleration patterns and transformations that feel modern, clean and aligned with the user's operative system.",
]
check_in_description = [
    "Check-in was designed to be easy to use and playful. Motion connects choosing a mood, adding an optional note, and saving the entry so the steps feel like one interaction. Each transition is brief enough to keep attention on the check-in itself.",
    "This screen set the direction for the rest of Mood Tracker. It established how much information to show at once, how the controls should look and respond, and how the app could give people room to reflect even in a brief interaction.",
]
journal_description = [
    "The Journal brings relevant entries from the past back into view. Full-text search helps people find notes by what they wrote, and activity filters let them narrow the list to the entries they want to revisit.",
    "A small unread dot on “On this day” signals that a memory is available. The prompt stays in the Journal, where people can choose to open it or keep browsing at their own pace.",
]
+++
