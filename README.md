# Winter Night Town: how it was made

![A frosted snow globe on a wooden stand. The words say: Fill my snow globe. It opens at midnight.](globe.jpg)

A squishy snow globe your friends fill for New Year's Eve. Press the frost until it cracks, squeeze it, and see who's waiting in your 2027. Then send it to friends. Each one drops in one little thing, and you can't see what until midnight.

**Play it:** https://winter-night-town.pages.dev/globe?s=github (free, in your browser, no sign-up, best on a phone)

The globe sits in a small 3D town, where you can also burn one thing from 2026 each night.

![The town at night: snowy cottages, a clock tower and a frozen lake](town.jpg)

This repo is the write-up, not the source code. It covers what I chose, what each choice cost, and what I'm still unsure about.

## The idea

I wanted a New Year ritual that takes three minutes a night. You let one thing go, and you ask for one thing. The harder question was what should still be there the next night.

## What changed after people saw it

The first version opened on a map of the whole town, with a lot of doors. Most of my first visitors left without tapping anything.

The part people understood at once was the snow globe, so I made it squishy: the frost cracks, the glass goes soft, and one of twelve characters is inside. Then I gave it a reason to be shared, because a globe that friends fill is more fun than one you fill yourself.

I'm still working on a simpler way in.

## Six choices

### 1. The town remembers you, not your words

You write a line, pick what it feels like, and burn it. The words are thrown away. What stays is what they became.

| It felt like | It becomes |
| --- | --- |
| Tired | a cat that sleeps when it likes |
| Wronged | a few little birds |
| Regret | a tree blooming in the snow |
| Lonely | a snowman |
| Can't let go | a kite |
| Worried | a row of little lamps |
| Hard to say | a star |

Your browser keeps which thing it was, where it landed and which night. It also keeps your wish for 2027, because the lighthouse has to light it on January 1, and your nickname if you give one. What you burn and what you wish for never leave your browser. If you send a friend a lantern, its message travels inside the link, and I don’t keep it.

When friends fill your snow globe, I keep which little things and emoji were dropped in, never any names, and delete them all after January 31.

I do count visits anonymously, like how many people burned something tonight and which feeling they picked. I also note which country each visit comes from, but I never save the IP address. I never see who you are or what you wrote.

**The cost:** if you switch phones, your town doesn't come with you.

### 2. No AI chat

There's an owl called Ember and a fox called Glow. Every line they say was written in advance.

**The cost:** Ember can't answer the exact thing you wrote.
**What I got:** an owl that never says something nobody planned, at 1 a.m., to someone who's tired.

### 3. You do the burning

There's no "delete" button. You hold the letter and move it slowly into the fire. If you let go, it stops. (There's a button that does it for you if dragging is hard.)

### 4. A place, not a picture

The first version was a flat illustration. It looked soft on a phone, and there was little to do once the letter was gone. So the town was rebuilt in real-time 3D with Three.js. You can turn it with a finger, walk down the lanes and go inside.

The town itself uses no image files. The houses, the snow and the animals are all built by code, and a small shader varies the color across each surface so it looks a little like paint.

### 5. The clock is real

The town goes by your own phone. The rope in the clock tower comes loose at midnight on December 31. Wishes light up on January 1. A letter arrives on January 7. Your eleven nights start whenever you first visit, and you can make up the ones you miss.

### 6. It knows it's only a game

It's for adults, and it isn't therapy. If something you write sounds like you might be in danger, the page shows helplines before anything else. That check runs in your browser too.

## How it was built

I described what I wanted, tried each version, and said what felt wrong. Claude wrote the code and the first drafts of the script. No AI runs inside the town while you play.

It's a small web page with no accounts. The only things it sends are the anonymous count and the snow globe drops described above. It opens in English, and the menu has Chinese, Japanese, Korean and Spanish.

## Where I'd like help

- The Japanese, Korean and Spanish lines haven't been checked by native speakers. Corrections are welcome.
- In your first five seconds, did you know what to do?
- Is eleven nights too many?
- Did anything make you want to come back the next night? If not, where did you stop?

Open an issue and tell me.
