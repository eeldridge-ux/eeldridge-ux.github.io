# Hype Voyage

> Twitch asked us to reimagine the Hype Train on mobile. Our team turned it into a voyage: a ship that sails around the stream as the chat supports the streamer together.

type ...................... Twitch design brief
brief ..................... Twitch
course .................... INFO-I 441, Fall 2026
product ................... Live-stream mobile feature
my role ................... Research, Figma screens, prototyping, presenting
team ...................... 5 designers
result .................... Honorable mention from Twitch
human page ................ #hype-voyage

## ── RESEARCH: WHAT VIEWERS TOLD US ──

Twitch told us new users are mostly on mobile, with shorter sessions, and that any new version still has to fit with paid support like Bits and subs without cluttering the screen. To hear from viewers, we drew on two Reddit threads a classmate posted asking what people like and dislike about Hype Trains.
"you're just throwing bits at a progress bar"
Reddit respondent, a classmate's thread
Others described the rotating emotes as FOMO and said they hide Hype Trains completely. Some streamers said they wanted more control over the train.
Our findings came down to three tensions. Reach: Hype Trains are Twitch's big moment, but they mostly happen for the biggest streamers, so many viewers have never seen one. Pride: supporters want their contribution to stand out. Permission: viewers who don't spend want in, but paying is the only visible way to take part, so most of chat just watches. That gave us one opportunity: give everyone influence, while giving paid supporters distinct recognition. We set three principles for the design: excitement, meaning, and cohesion.

## ── CONCEPT: A VOYAGE INSTEAD OF A PROGRESS BAR ──

The ship sails a loop around the edge of the stream past four stops, each revealing a reward the streamer set, toward a destination like a personal-best attempt. Bits, subs, and gifts move the ship. Free actions build morale, which never moves the ship on its own but makes every paid contribution move it further. Viewers who stay aboard collect passport stamps, and everyone aboard at arrival gets a postcard with a captured moment from the stream.
If the ship doesn't make it, it drops anchor at the last stop for a layover, and the next voyage starts from there. A Versus mode lets two streamers race their ships.

## ── SCREENS: THE VOYAGE ON MOBILE ──

- Screen 01 In transit: the ship sails the stream's edge, and chat shows who boarded and who pushed.
- Screen 02 Arrival: everyone aboard gets a postcard, and every stamp goes up a level.
- Screen 03 Passport: stamps level up, and a layover keeps your place for the next trip.
- Screen 04 Versus: two chats race their ships, and the rival's powder keg can slow you down.
- Screen Landscape, chat closed: the voyage stays on the edge of the stream instead of covering it.

## ── MY PART: WHAT I DID ──

Hype Voyage started as a teammate's concept, and the team chose it as our lead direction. I contributed research and Figma screens, and worked out the screens and interaction details most likely to cause problems. I used Swift and React to prototype parts of the experience, and I presented a core section of our pitch.
I pushed for the experience to be easy to minimize or hide, and built for both landscape and portrait.

## ── OUTCOME: HONORABLE MENTION ──

Stephen Hicks, Principal UX Researcher at Twitch, reviewed five teams' concepts and gave Hype Voyage an honorable mention.
"The best free-to-paid loop in the room."
Stephen Hicks, Twitch, final critique
He named morale the strongest free-to-paid mechanic, called the layover the best recovery path, and said we made the clearest connection to Twitch's Q4 business goals of any team.

### What I'd change
- Make progress, the destination, and real rewards obvious on a phone. A thin line around the video and placeholder rewards hid a strong system.
- Lead with a voyage the streamer starts on purpose, so it never launches at the wrong moment.
- Simplify. Ports, stops, Studio, Versus, and Fleets added up to a lot for creators to set up.
- Show the research clearly: what we wanted to learn, who we talked to, and how many. And keep the pride insight in the final story.

/* EOF */