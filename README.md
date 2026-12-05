# Quote Generator — Aaj Ki Prerna

Ek click par naya motivational quote dikhane wala chhota web app.

## Features
- "Naya Quote" button se random quote
- Quote copy karne ka button
- WhatsApp par quote bhejne ka button
- Saaf, padhne me aasan design

## Kaise chalaye
1. `index.html` par double-click karo.
2. "Naya Quote" dabate raho, har baar naya quote aayega.

## Code me kya seekhna hai
- Quotes ek list (array) me rakhe hain: `const quotes = [...]`
- Random quote: `Math.floor(Math.random() * quotes.length)`
- WhatsApp share link banana: `"https://wa.me/?text=" + encodeURIComponent(...)`

## Interview me kya bolna hai (3 lines)
"I built a quote generator that shows a random motivational quote on every click. It also has copy and WhatsApp share buttons. I learned arrays, random numbers and sharing links in JavaScript."

## Aage kya add kar sakte ho
- Apne khud ke quotes add karna, quote ko image ke roop me download karna.

## GitHub upload
- Repo naam: `quote-generator`
- Description: `A motivational quote generator with copy and WhatsApp share features.`
