Everyone who uses AI everyday comes across some strange responses.  I'll list a few here as they come up.

***

I was asking Google's Gemini to give me an overview of WorldObjects in my game sourcecode, and it came up with this...


A WorldObject doesn't do much on its own. Its main job is to:

Define Identity: It tells the game what पुलिस is by using the WorldObjectKind enum (e.g., an Agent, an Item, a Portal). It also holds a unique objectId.
Act as a Directory: It discovers and holds references to all the other WorldModule components attached to the same GameObject. This allows different systems and other objects to easily find the capabilities of any given object. For example, to make an agent move, another script can get its WorldObject, find the MotionModule, and then issue a command to it.


**_Of course I pasted that odd looking word into a google search bar, and it immediately suggested I call 911, the emergency number..._**

**_पुलिस_**

Help is available
Speak with someone today
Police, Fire or Ambulance
[Call 911](tel:911)
[Official Website](https://www.911.gov/)
[Learn more](https://support.google.com/websearch/?p=crisis_prevention_info&hl=en)


**_What language is that in?_**

The word पुलिस (pronounced pulis) means "Police" and is primarily written in the Hindi language. 
It uses the Devanagari script, which is shared by several other South Asian languages where the word appears in identical or nearly identical forms:
Hindi: पुलिस (pulis)
Nepali: पुलिस (pulis)
Bhojpuri & Magahi: पुलिस (pulis)
Marathi: Similar, but often written as पोलीस (polis) 
The word is a loanword borrowed directly from the English "Police". While Hindi has more formal indigenous terms like आरक्षी (Arakshi) or नगर-रक्षक (Nagar-rakshak), पुलिस is the most common term used in daily conversation and official signage across India and Nepal. 
Would you like the translation or pronunciation of this word in another specific language?


**_I want to know why Gemini put this symbol/word in a response to me when I was asking it about  how to write a game (in English), and it seemed to roughly fit into the sentence given to me instead of the word "help"._**

The appearance of the Hindi word पुलिस (Police) in an English response about game design is a technical glitch known as a multilingual hallucination. 
AI on Google Search, which is powered by the Gemini family of models, are trained on large datasets with many languages. Sometimes, the model might output a word in the wrong language. 
Reasons for this happening:
Multilingual Overlap: AI models often process concepts in a way that blends different languages. If the model was thinking about a game mechanic involving rules or order, the internal logic might trigger the Hindi word for "police" instead of an English equivalent.
Verb vs. Noun Confusion: In Hindi, पुलिस can be used as a verb to mean "to monitor" or "to maintain order". If the game design prompt mentioned checking variables or monitoring player actions, the AI might have reached for this "verb" form but defaulted to the Hindi script.
Contextual Drifting: AI on Google Search can lose track of the specific language instructions (English) after several prompts, especially when dealing with complex logic like game code or mechanics. 
To fix this, you can tell the model to rewrite the sentence in English. You can also use specific formatting, like JSON, to force the model to stay within an English-only technical framework.