## Warm-up

LifeCache relies on several cornucopian principles:

- C1 Personal: Each user has a personal archive that they can search with questions such as "When did I last meet Alex?"
- C2 Variety: LifeCache keeps a wide range of daily data, from photos and videos to messages and documents, for users to search later.
- C4 Shareable: Users can pass on a curated legacy archive after death, making their saved memories available to others.
- C8 Eternal: The lifetime archive and the option to pass it on after death assume that stored content will remain available over the long term.
- C9 Ephemeral: Automatic capture saves everyday data without requiring users to decide whether they will ever need it again.
- C10 Rich, cross-modal and ubiquitous: LifeCache brings different types of personal data into one searchable archive and uses AI to produce automatic life summaries.
  

## Part A

### E1. Does the design encourage infrastructural expansion or obsolescence?

Yes. 
As LifeCache keeps photos and videos from phones and smart glasses over a user's lifetime, the amount of storage needed keeps growing. Even if the number of users stays the same, the provider would eventually need to add more storage hardware.

### E2. Does the design encourage increased infrastructural use?

Yes.
LifeCache automatically indexes new data and generates AI summaries, even when users are not actively searching their archives. These background tasks require processing power and consume energy regardless of how often users revisit their memories.


### E3. Does the design mitigate or reduce infrastructural use in some way?

It depends. 
For example, a user could ask "When did I last meet Alex?" and get an answer without going through several video recordings. This could reduce data transfers, but generating summaries and maintaining the search index also require computing resources.

### E4. Does the design encourage digital waste, or avoidance of it?

Yes, it encourages digital waste. 
LifeCache automatically saves everyday content, including short voice recordings and photos that users may never look at again. A photo of a shopping list, for example, could remain in the archive for decades even though it was only useful for one afternoon.

### E5. Does the design promote the sharing of infrastructure?

No, at least not explicitly. 
Each user has a separate archive with their own search history and AI summaries. Although the legacy archive allows users to pass on their memories to others, the design does not specify how users could share storage or processing resources to reduce overall demand.


## Part B

### R1. What if everyone used LifeCache?

I assumed that 8 billion people start with empty archives and each save 1 GB a day. I used 1,000 MB per GB and 365 days per year.

| What one person saves each day | Assumption | GB/day |
|---|---|---:|
| Video from a phone or smart glasses | 15 minutes of 1080p video at 3 GB/hour | 0.75 |
| Voice recordings | 1 hour of clips at 50 MB/hour | 0.05 |
| Photos | 30 photos at 5 MB each | 0.15 |
| Messages, emails, documents and location history | 50 MB in total | 0.05 |
| Total | | 1.00 |

I assumed that data accumulates evenly, nothing gets deleted and the storage factors stay constant. I counted one copy of the original files and left out backups, AI processing, search indexes and data transfers.

| Estimate | Year 1 | Year 10 |
|---|---:|---:|
| Archive per person at year-end (GB) | 365 | 3,650 |
| Average storage per person during the year (GB) | 182.5 | 3,467.5 |
| Per person at 0.04 kg CO2e/GB-year (kg CO2e/year) | 7.3 | 138.7 |
| Per person at 2 kg CO2e/GB-year (kg CO2e/year) | 365 | 6,935 |
| Worldwide, low estimate (Mt CO2e/year) | 58.4 | 1,109.6 |
| Worldwide, high estimate (Mt CO2e/year) | 2,920 | 55,480 |

I used the average of the opening and closing archive sizes because a video saved in December only takes up storage for part of that year. To get the global figures, I multiplied the emissions per person by 8 billion and divided by 1 billion to convert kg to Mt.

In Week 2, my phone, laptop and Wi-Fi router used an estimated 114.35 kWh per year. At 198 g CO2e/kWh, that comes to 22.64 kg CO2e per year. Even the low estimate for LifeCache storage in year 10 is about six times that amount per person.

Preist et al. (2016, p. 1324) cite an estimate of 253 Mt CO2e for global digital infrastructure in 2007. In year 1, my estimates range from 23% to about 12 times that figure. By year 10, even the low estimate is about 4.4 times the 2007 figure.

The 2007 estimate gives a sense of scale, but it doesn't tell us how much the planet can sustain. Video accounts for 75% of the data in my estimate, so I would start by limiting how much footage LifeCache keeps. A smaller archive powered by low-carbon electricity might fit within environmental limits if the energy and materials needed for storage also stayed within a fixed budget.

### R2. Could LifeCache cope with limited infrastructure?

It depends on where LifeCache stores and processes the data. A phone could still record a voice note during an internet outage, but a user might be unable to search past conversations if the index is only available online. The current design doesn't say which features work offline.

### R3. Does the business model depend on continued growth?

Yes. Whatever the pricing model, the promise of a lifetime archive assumes that storage capacity can keep growing. Even if nobody new signs up, existing users keep adding photos and videos every day. If the cost per GB stays the same, the provider may eventually have to raise prices or limit how much users can keep.

### R4. When would the social benefits justify the cost?

I think LifeCache would be most useful for people with memory problems. Someone with dementia, for example, could check a short summary of what they agreed on with a caregiver that morning. Even with limited electricity or bandwidth, I would prioritise this feature and cut smart-glasses video first.

### R5. What could a limited version still offer?

I would let users save selected photos and short voice notes on their phones and search them by date or a name they add themselves. This would take up some phone storage but would need no network connection or remote AI processing. It could still help people recall recent events during a prolonged network outage, as long as they could occasionally charge their phones.

### R6. Does LifeCache encourage a healthy relationship with technology?

No, I think it encourages dependency. If I relied on AI summaries to remember my past, I might stop trying to recall things myself and overlook errors in the summaries. I also think forgetting some everyday details helps us focus on what matters. Relying on an online archive would make access to those memories dependent on the availability of the service.

### R7. Is LifeCache in tune with my values as a designer?

Not in its current form. My R1 estimate shows that each person would accumulate 3,650 GB of data in ten years, and I find the environmental cost hard to justify for everyday memories. I believe we should rely on our own memory, take notes or talk to others when we can. I would support a Lite version for people with memory problems or for preserving a few meaningful memories, such as a recording of a relative's voice.


## Part C

I used the same 1 GB per person per day as in R1. Each estimate changes one feature at a time and counts only what LifeCache adds to the archive. I assumed that the phone prepares the files before uploading them.

### 1. Let users save the last 30 seconds of video

During a recording session, the phone or smart glasses would keep the last 30 seconds of video in temporary memory. A tap would save that clip. Otherwise, new footage would overwrite it.

This would slow the growth of the archive (E1) and keep unwanted footage out of it (E4). The camera would still use power, and users who tapped too late could miss the start of a moment they wanted to keep.

At six clips a day, the user would save 3 minutes of video at 3 GB per hour, or 0.15 GB. The daily total would be 1.00 - 0.75 + 0.15 = 0.400 GB per person

### 2. Make voice recordings searchable and let users keep selected clips

The phone would transcribe voice recordings locally and let users mark the parts they want to hear again before it deletes the rest of the audio. I could look up what I agreed to do after a meeting and still save a recording of a relative's voice.

Keeping the transcript and a few clips would reduce uploads (E2) and the need for additional storage (E1). Transcription would use phone battery, and users couldn't check a transcription error against a recording they had discarded.

I assumed 1 MB for a full hour of text with timestamps and 6 minutes of saved audio at 50 MB per hour. Together they take up 6 MB, so the daily total would be 1.00 - 0.05 + 0.006 = 0.956 GB per person

### 3. Save smaller photo copies by default

LifeCache would resize photos on the phone before uploading them. The smaller files would use less bandwidth (E2), and making them the default would let users save space without changing any settings (E3). A photo might still be clear enough to recognise a friend, but small writing on a whiteboard could be hard to read when zooming in.

At an average of 1 MB per photo, 30 photos would take up 0.03 GB. The daily total would be 1.00 - 0.15 + 0.03 = 0.880 GB per person

### Combined estimate

| Data added per person per day | LifeCache (GB) | LifeCache Lite (GB) |
|---|---:|---:|
| Video | 0.750 | 0.150 |
| Voice recordings and any transcripts | 0.050 | 0.006 |
| Photos | 0.150 | 0.030 |
| Messages, emails, documents and location history | 0.050 | 0.050 |
| Total | 1.000 | 0.236 |


## Reflections

Designing a digital service means considering the limits of energy, materials and human attention from the start. LifeCache needs electricity and storage hardware, but I doubt I would ever revisit years of daily recordings. I could justify the environmental cost of a memory aid for people with dementia, but offering the same service to everyone raises a different concern. Based on my R1 estimate, one million users would generate about 0.007 to 0.37 Mt CO2e in the first year, compared with 58 to 2,920 Mt for eight billion users. In Hilty and Aebischer's three-levels model, the electricity used by storage servers is a direct effect. An enabling effect could be obsolescence, as older phones might struggle with on-device transcription in LifeCache Lite, encouraging users to replace otherwise functional devices. A possible systemic effect is a rebound, where smaller photo files encourage people to save more photos and offset some of the storage savings.