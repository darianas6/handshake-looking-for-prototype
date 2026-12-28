# "Looking for" prototype

My take on the "Looking for" feature on a Handshake student profile. It uses made-up data and is not the real Handshake.

Live: https://handshake-looking-for-prototype.vercel.app/

## The problem

The questions in "Looking for" feel very independent from each other. This information shows up on your profile for recruiters, and it is easy for it to not be cohesive. For example, I could be looking for a campus job with the role of third grade teacher and the industry biotechnology.

As college students and recent graduates, we don't always know which role we might enjoy or dream of starting our career in. For me, everything works around my major, but I could pick any role, even one with nothing to do with it. Intern and regular roles also appeared together, so when looking for an internship I wasn't sure which to choose.

## What my prototype does

- **Recommended roles:** roles are based on your major, to help guide the start of a role search while keeping it general.
- **Internships:** if you are only looking for an internship, you see intern roles.
- **Campus jobs:** these show roles from your own school.
- **Industries:** you can pick a top three if you are sure, choose no preference if you are still exploring, or exclude some.
- **Networking and inspiration:** you choose industries you want to explore or talk to people in, not specific roles.
- **Locations:** as an international student, I am very open to moving for an opportunity, like a summer internship in California. You can select all of the United States instead of every state.
- **Profile:** saved choices are grouped so they are easier to read.

## How to run it

Open the live link, or download `index.html` and open it in a browser. Click the pencil next to "Looking for", make your choices and click Save. Refreshing the page clears them.

## AI tools and my rules

I used Claude. I didn't want AI to do everything for me, so I guided each feature and fix, went step by step and tested as we went to make sure it was what I wanted. AI wrote much of the code and helped most with matching Handshake's style, including the profile page with a made-up student. I made corrections to the colors and to how I wanted my selections displayed.

## One AI suggestion I threw out

AI suggested removing Industries. I kept it and narrowed it down instead. Choosing a specific industry may not be as important for a student, so I wanted a "No preference" option. I also wanted exclusions, because that is something I might care about to match my values, such as not wanting to work in the military industry. I added a top three for students who are sure.

## One choice about the code

The example data is written into the code and there is no database, since a real version would connect to Handshake's data. I wanted sample data I could control to make my points, like adding all of the United States and every state for locations.

## Assumptions

- Students might be overwhelmed by specific roles and industries while exploring, and want to stay open until they know what area to go deeper in.
- Networking and inspiration is more useful when you can choose an industry.
- Handshake knows your university from your account, so it could help find campus jobs there. The prototype fakes this with sample roles.
