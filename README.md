# "Looking for" prototype

A redesign of the "Looking for" feature on a Handshake student profile. It uses made-up data and is not the real Handshake.

Live: https://handshake-looking-for-prototype.vercel.app/

## What it does

- Recommends roles based on major, and matches them to job type (such as intern roles for internships)
- Limits campus jobs to the student's school
- Lets students pick up to three industries, choose no preference or exclude some
- Gives networking its own industry choices
- Allows all of the United States as a location
- Shows saved choices grouped on the profile

## How to run it

Open the live link, or download `index.html` and open it in a browser. Click the pencil next to "Looking for", make your choices and click Save. Refreshing the page clears them.

## AI tools and my rules

I used Claude. I decided the features and fixes, and worked step by step, testing as we went. AI wrote much of the code and helped most with matching Handshake's style. I also used AI to build the profile page around my change to match Handshake, with a made-up student. I corrected the colors and how saved selections are displayed.

## One AI suggestion I threw out

AI suggested removing Industries. I kept it, because students may still have preferences or values, such as not wanting to work in defense. I added a top three, "No preference" and exclusions instead.

## One choice about the code

Majors, roles, industries and locations are sample data written into the code, with no database. A real version would use Handshake's data. Sample data let me control what appears and demonstrate my ideas, such as choosing all of the United States instead of each state.

## Assumptions

- Students who are still exploring may feel overwhelmed by specific roles and industries, and want to stay open while finding what to pursue.
- Networking is more useful when students can name the industries they want to explore.
- Handshake knows a student's university from their account, so campus jobs could be limited to that school. The prototype fakes this with sample roles.
