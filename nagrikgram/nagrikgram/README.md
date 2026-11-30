# Nagrikgram (voice-first civic complaints, India)
Run: `docker compose up` then open http://localhost:3000 (use Chrome or Edge for voice; other browsers get the type-instead fallback).
Voice: Hindi/Hinglish replies are converted to Devanagari before speaking so the hi-IN voice reads them with a natural accent (install a Hindi voice on the device if none is found).
Flow: say your area -> confirm ward -> speak a problem -> confirm -> it appears in the feed -> simulate leader reply -> confirm fixed -> spoken ward report card.
All data is demo data stored in the browser. No API keys. Voice commands: "feed", "report card", "dobara bolo", "wapas", "ghar".
Languages: pick one in the top-right list (Hindi, English, Marathi, Bengali, Tamil, Telugu, Gujarati, Kannada, Malayalam, Punjabi, Odia, Urdu). It sets the mic language, and any text in these scripts is read aloud with the matching voice. Install that language's text-to-speech voice on the device for the best accent.
Speech: each message is spoken as one utterance; Hinglish is converted to Devanagari for the Hindi voice, and falls back to the English-India voice if no Hindi voice exists.
