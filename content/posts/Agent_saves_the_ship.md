---
title: "An Agent Saves the Ship"
date: 2026-12-07
tags: ['ai','ml','sailing']
draft: false

---

I wrote earlier this year about the impact of agentic software on my efforts to [refit and sail a classic cutter-rigged sailboat](https://pirate.baby/posts/sailboat_ai/). Most of what I discussed was planning, organization and coordination - delegation of white-collar work, a move that has really become table stakes agentics since then. But this story is not about an agent drafting email replies or organizing my calendar, or any of the helpful-but-mostly-benign use cases to which we've all grown accustomed. Last night, the onboard agent of my sailing vessel *Defiant* prevented us from shipwreck. The agent saved the ship, and her crew, from mortal peril. 

Beyond this being a good sea-story, I think the events serve as a way for people whose lives have not yet been irrevocably altered by genAI (i.e. people other than software engineers) to contemplate what agents look like when applied to everyday life.

> ### _Last night, the onboard agent of my sailing vessel *Defiant* prevented us from shipwreck._

_Let's begin_. 

## The Anchorage

We are tucked into the south end of the harbor outside Carolina Beach, NC. Anchoring here is tricky; the harbor is effectively on the Atlantic Ocean (just a quick walk across town to sit on an ocean beach) so protection is marginal. The topography is erratic, worse so the farther north you get in the anchorage, and the city mooring balls take up all the good deep water at the southernmost end. There is also up to 3ft of tide swing - a spot measuring 8ft deep at high tide can drop to 5ft at low. For a vessel like _Defiant_ that sits almost 6ft below the water, that would be a serious problem. 

**How serious are we talking about?** The water under a floating boat is a lot like the foundation of a house. Remove a little foundation (say, 5ft of water under a 6ft deep boat) and the boat is stuck - an inconvenient and embarrassing situation requiring a tow boat rescue. Embarrassing yes, but not the end of the world. Remove a bit more water (say, 3-4ft under a 6ft boat) and things get dramatically worse. The boat will fall to one side and can potentially smash into rocks, logs, etc. that have collected around the grounded vessel. For a number of reasons, she very well might sink. A tow boat may or may not be able to pull the boat clear, and the boat will likely be destroyed in the process. For those on board (myself and my dog) such a wreck would mean a cold, dark swim to shore, assuming I am not too injured in the crash to cover the half-mile backstroke. 

{{< figure src="/images/agent-saves-the-ship/rising-tide.jpg" caption="A grounding shipwreck is quite often fatal for the boat in question" >}}

## The Trouble with the Tech

Like most modern sailors, I navigate with a _chart plotter_ - effectively a sophisticated _Google Maps_ designed for marine use. My chart plotter includes an anchor alarm feature - you set the alarm when you drop anchor, and based on how much chain you've let out, a "swing fence" is created; this is the circle you are expected to stay inside. If the boat's GPS moves outside the fence, fire alarm klaxons go off all over the boat.

{{< figure src="/images/agent-saves-the-ship/chart-plotter.jpg" caption="Most chart plotters have some kind of built-in anchor alarm to let you know when you have gone adrift" >}}

There are two problems with an anchorage like Carolina Beach Harbor that render the basic anchor alarm not up to the job: the depths in the harbor are not well charted and change often, and the bottom is "3ft of mayonnaise" (the harbormaster's words) - very soft mud that requires a whole lot of heavy chain on top of the anchor to keep it set. 

The first problem means you can be in 15ft of water, set your anchor alarm, and a wind change can swing you into a hidden 5ft shoal you didn't know was just off to your left. The second means you may let out 200ft of chain but only swing 50ft around (the rest piled on the bottom to hold you tight). You won't really know this is the case until you've been in place for a bit. 

I asked the agent if there was a plotter setting to enable depth watch on the anchor alarm (why bother reading the manual when you can prompt?). My plotter only had the standard always-on depth alarm, which I find both useless and dangerous. Depth sensors send false alarms constantly when you are underway, and the very last thing I want is for my brain to learn to ignore those sirens; if they go off, the emergency _must_ be real. 

So I told the agent to fix it. 

```markdown
Write a plug-in for the plotter for an anchor depth alarm. 
Have it trigger only when the anchor is set; the depth alarm should arm
and wait for a full 30 seconds of shallow readings before sounding 
the klaxon. Add a button to configure the depth. 
Test the plug-in and install it on the plotter.
```

I left the agent to work and headed into town for coffee and a dog walk. When I returned, the new "depth" button was on my chart plotter screen. 

{{< figure src="/images/agent-saves-the-ship/new-button.jpg" caption="The onboard agent added this feature to my chart plotter while the dog and I were on the beach" >}}

:bulb: **Note:** I use OpenPlotter which is an open source charting tool. Most flavors of PC/Unix-based plotters support plug-ins of some type.

## The Alarm

The klaxon and the red cabin strobe went off a little before 1am. I half-fell out of bed as the bow was pitching hard; I could hear the wind and the rain pounding the deck. The newly minted anchor alarm was flashing on the main navigation screen - we were still inside the bounding box, but depth had dropped to 5ft and was still falling. As I stumbled aft and swung from the cabin handrails, I switched on the internet (_Starlink_ guzzles power so I turn it off at night) and grabbed the all-weather ship's tablet and my rain jacket; throwing open the companionway hatch was like stepping into a garden hose. 

Bad things happen fast in these situations. Visibility was zero, so I cranked over the motor and did my best to point her bow due south, but the helm refused to respond. We were already sliding up onto the shoal and the storm was pushing us hard in the wrong direction. The wind was blowing so hard that a pair of shoes I had left on the bow to dry out (so much for that idea) took flight and bounced along the deck and over the dodger. I watched in groggy horror as the depth gauge continued to creep down - 4.6ft, 4.5ft, 4.4ft...

I pushed the voice prompt on the chat agent and screamed into the tablet: 

```markdown
We're aground. 
I am going forward to winch us back, I need you to find us a deep spot 
to get unstuck so I can motor us out of this mess! 
Find it and mark it on the chart as fast as possible.
```

I honestly didn't stop to think about how the agent would do what I asked - the charts mark this section of the harbor as 5-30ft ("anyone's guess how deep it is here"), and there was no reference MCP for it to call. No matter, I needed to get to the bow and start pulling. 

_Defiant_ has no windlass (a big winch used to haul up anchor) - I weigh anchor by hand, which in calm conditions is little more than a gym day. I wedged the tablet behind a deck cleat and started pulling with all my body weight, feet sliding across the deck in the heavy rain. The depth measurement froze still at 4.3ft, and then with agonizing lethargy ticked up to 4.4ft. A big purple spot appeared on the chart plotter, to our port side (left) - while I was pulling her starboard (right). 

I scrambled back down the deck, locked the helm hard over to port, put the motor in gear, and then back again to the bow to drag as much chain in that opposite direction as I could. The boat shuddered, the chain snapped hard in my hand for what felt like several minutes... and the depth counter suddenly, almost instantly, read 6ft. We were free! 

{{< figure src="/images/agent-saves-the-ship/Visitors_holding_capstan_bars_turn_the_capstan.jpg" caption="One of these would be helpful at times like this." >}}

## But How?

A script the agent had created earlier while building the plug-in was still recording depth measurements in a debug log. These logs gave the agent depth readings and GPS positions for each measurement. As we dragged across the anchorage that night, the script inadvertently captured enough of a profile of the bottom along our path for the agent to make an "educated guess" where the nearest deep water pocket to our position would be. I didn't tell the agent how to solve the problem, or what resources it had, and that didn't matter. In fact I didn't _know_ it was still doing this, because I hadn't paid attention when it was building the plug-in earlier. None of that mattered - at the moment I needed it, the agent had an answer. 

## The Aftermath

Dragging anchor in a blow will set your nerves on edge for the evening - every gust you'll run outside and take bearings to be sure you are staying put. I asked the agent "are you sure we aren't dragging" more to exorcise my concerns than with any expectation of a helpful response. 

The agent did some quick trigonometry and determined: 

1. We were holding within 1 meter of the same position and moving along the expected line of travel given the current wind speed/angle, bow heading, current, and the 100ft of chain I'd put out.

2. My anchor mark was wrong by about 13 meters - a side effect of setting it after I dropped the hook (this happens when you are single-handed: you can't haul chain and push buttons at the same time). The agent triangulated where the anchor actually was based on 5 minutes' worth of measurements and corrected it in the chart plotter. 

3. Something was dragging us slightly to port - this was because I had left the boom tied far out to expose the solar panels during the day. Bringing it back in fixed the measurements. 

{{< figure src="/images/agent-saves-the-ship/anchor-dragging.png" caption="Good night, sweet robot" >}}

I woke several times that night; each time I ran the agent's new `/anchor-dragging` skill to be sure we were not showing any signs of drifting again - and then went back to sleep. Instead of the paranoid second-guessing that keeps one up ("Wasn't that lighthouse farther north before?") I actually got some rest. 

## The Analogs

People have been sailing this harbor for hundreds of years, and they have avoided shipwreck on these shoals without the aid of genAI. Is this the threat of AI-induced helplessness we keep hearing about, or something else? A few points come to mind: 

- **The deep, better protected section of the harbor is no longer open to anchoring and requires paid use of a mooring ball.** The places where a wooden tall ship would typically have made port in the 1500s now require a major credit card. 

- **A second stern anchor** would help a lot to keep _Defiant_ put. That is on the shopping list but is not a cheap item, and it'll take time to fit properly. This is doable, just hasn't been done yet. 

- **Crew.** The dual anchor alarms replace bodies keeping watch; for a voyage like this we'd need at least 3 shifts, so a licensed captain (typical wage ~\$500/day) and a deck hand (typical wage ~\$200/day) at minimum. That's \$700 a day to hope a weary set of human eyes in the 1am black is as accurate as GPS and depth sensor sampling every 500ms (hint: they aren't). 

- **Schedule.** I needed to be at my desk working today (it's a Monday), so a move south to an anchorage with better holding was just not an option. 

Could a wooden tall ship with the run of the harbor, better ground tackle, more crew and no meetings this morning have weathered the night better than myself, my 17lb Chihuahua and my AI agent? Probably. But I think my experience is more a testament to what is now possible with few resources, and less a condemnation of agentic-powered infantilization. 

## The Morning After

This morning the onboard agent cleaned up those logs and that script. It also opened a subsequent feature request with the chart plotter's maintainer on my behalf. I am headed into town to walk the dog, instead of sitting on the shore in a Coast Guard rescue blanket while watching my home sink below the water's surface. 

{{< figure src="/images/agent-saves-the-ship/graveyard.jpeg" caption="This shoaling was almost a very permanent location for _Defiant_" >}}

## What Does This All Mean?

Damned if I know. This morning I was struck by a single fact from all of last night's events: in the moment of greatest fear and danger, my first instinct was to power up the internet and reach for my agent. Not a PFD or a spear gun, but a tablet with a chat window. What's more, my instinct proved correct; an AI agent was the right tool for the job. 
