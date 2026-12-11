## MyTimetable

### What it is and when to use it.

MyTimetable is the system that manages enrolment to tutorail sessions. The 2027 version should be available here:   
[https://mytimetable.anu.edu.au/odd/admin/adminLoginExe.do](https://mytimetable.anu.edu.au/even/admin/adminLoginExe.do)   
But not until **WHEN? It's the 2026 version now**.  Note the URL scheme: for an even-numbed year, change 'odd' to 'even'.

When you log in, you'll see a bunch of helpful linked pages. To find your course, enter it into the search box at the upper left. Clicking it will give you an overview, including each section and the ability to generate excel lists. You'll also get an

If you then click `Manage Subject`, you'll get a different screen. You'll typically have one or two lectures listed on the left sidebar, plus one Tutorial (`TutA`). This will show you current enrolments, and also how many students have allocated to a tutorial. There will be a warning if there are not enough spots.

Click that tutorial, and you'll get a screen that allows you to manage various things around the sections. The most useful, buffering, is described below.

Students mostly allocate themselves. You can also manually assign students to sections with `Allocate`, but the only time that makes sense is if someone has an [EAP](eaps.md) that gives them priority for enrolling in a section. `Waitlist` allows you to manage a waitlist; I would encourage you to ignore this. Students should be able to swap sections for the first few weeks anyway, so just tell them to allocate and swap if they can.

In general, you want students to handle the allocation as much as possible.

### Buffering sections

The most useful tool is buffering. If you look at the tutorial screen, you'll see each section, along with 'room capacity', 'planned size,' 'adjusted size', and 'buffer'. Adjusted size = planned size + buffer, and determines how many students can enrol in a section. If you then click `Buffers` you can add a buffer to some or all sections. This is handy for many things:

- We want sections to be about 25 students. The adjusted size often starts at 27 or 28. So enter a buffer of -3, and you'll have 25. (Note the negative: negative numbers reduce size. buffers are always relative to the adjusted size, so if you add a buffer of -3, you remove it just by changing the buffer to 0).
- You can dynamically change these through the first few weeks. You have access to MyTimetable before students do, by a few weeks.  I often set adjusted size even lower--say, 20--and then open things up after sections start filling.
- If a section is at 25 but you need to shove one more person in, you can manually allocate and there will be room.
- If you set buffer = -adjusted size, you close off a section. This is useful early on if you think you won't have enough students to fill all the tutorials. Close off the least attractive ones, and then you don't get stuck with 4 people in a tutorial. It's possible to close a section after students start allocating, but much harder. Whereas you can always reopen it if enrolments pick up, just by reversing the buffer.
- You can make sections bigger too. But you can't make a section bigger than the Room Capacity -- that's a hard limit. You can't overload it with a manual allocation either. 
