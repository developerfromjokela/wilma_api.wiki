Wilma's REST API is a "private" API, so it's not freely available. You'll need an API key from visma (or other ways (at your own risk)) in order to use this API.

## Reliability

Visma has a big problem with reliability of their APIs.
They can change how they behave, despite their documentation (even offical ones).
In one Wilma server certain things behave differently than others.

i.e. Exams. Yes, they've managed to make this simple thing complex and unreliable.
Exams have virtually no documentation from Visma, only URL where they can be retrieved.

So I couldn't guess ahead that Wilma API's Exams can have no course ID in it etc.

Keep in mind that What I've documented is as far as I've reached the Wilma API's rabbithole. 
There can be a lot of "WTF" moments with this API. I try my best to keep this up to date.

When you start designing client libraries, remember to always check if the JSON key or object exists. ALWAYS, because if you don't, it will likely cause you a crash.

You (sometimes even I) cannot simply know how will API behave with you.

Thank you for reading, let's continue the documentation