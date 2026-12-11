---
layout: project
title: "Boeing 737 MAX: An Engineering Ethics Case Analysis"
description: Engineers and Society
skills: [Engineering Ethics, Case Study Analysis, ASME Code of Ethics, Technical Writing]
image: /assets/images/Boeing737MAX/cover.jpg
imagealt: Title card for the Boeing 737 MAX case analysis
---

One flight before Lion Air Flight 610 crashed, another crew had faced a similar malfunction on the same Boeing 737 MAX. Those pilots saw conflicting airspeed and altitude readings, felt the control column shake, and had to keep correcting an automatic command that pushed the nose down. They cut power to the electric trim system and landed using manual trim. On Flight 610, all 189 people aboard died. Less than five months later, Ethiopian Airlines Flight 302 crashed, killing another 157 people \[1, pp. 2–3\].

I keep coming back to that first landing. If I were defending the design, that flight would be my strongest evidence. The pilots recognized the problem and knew what to do. If I were signing off on the design, though, I would want to know how reliably another crew could reach the same diagnosis with several warnings competing for their attention.

Using Luegenbiehl and Clancy’s framework \[3\], \[4\], I would ask three questions. Should Boeing have allowed one sensor to trigger repeated nose-down commands? What did Boeing owe the people responsible for pilot training when the design changed? Should engineers have recommended approval before testing how crews would respond to the entire sequence? I would have withheld approval. Testing the full sequence was the best way to find out whether the demands of the design matched what pilots had been trained to handle.

The Maneuvering Characteristics Augmentation System (MCAS) was designed to help the MAX handle more predictably at high angles of attack. In its original form, it could act on a falsely high reading from a single angle-of-attack sensor. A falsely high reading could cause MCAS to move the horizontal stabilizer in a direction that pushed the nose down. A pilot could reverse that movement with electric trim. If the reading stayed high, MCAS could issue another command about five seconds later \[1, p. 4\].

That five-second interval matters. Imagine correcting an unexpected movement, seeing the airplane respond, and turning your attention back to two instruments that disagree about your altitude. Now the airplane starts doing it again. On Flight 610, the first officer asked air traffic control to verify the altitude. During one six-minute stretch on that flight, the crew countered more than twenty automatic nose-down inputs \[1, p. 2\]. They were actively correcting the problem while trying to figure out what information they could trust.

Week 8 drew a distinction between what we observe and what we infer \[3\]. Boeing tested a single unintended activation. Its engineers and test pilots assumed that repeated activations would be no worse \[2, p. 17\]. The National Transportation Safety Board found that the simulator tests also missed how the combined warnings could affect which problem pilots addressed first \[1, p. 8\]. On Ethiopian Airlines Flight 302, the captain fully countered the second automatic input, yet the plane was still trimmed nose-down \[1, p. 3\]. Correcting the latest movement could still leave the crew dealing with the effects of the first one.

Who knew enough to challenge that assumption? The Federal Aviation Administration’s flight test team knew about major changes to MCAS. Some FAA certification engineers and officials responsible for pilot training told investigators they were unaware of those changes \[2, pp. 9–10\]. That gap alone tells me little about anyone’s intentions. It does make me question what it means to say that Boeing informed the FAA. To me, transparency means that the people deciding what pilots need to learn understand how the system can fail, what the crew will see, and which responses the design assumes.

The fourth canon of the American Society of Mechanical Engineers calls for faithful service to an employer. The first gives public safety priority \[3\]. I can see why an engineer would resist delaying a program to test every imaginable combination of failures. But here, a single faulty reading could account for several warnings and repeated commands. Testing those effects together was a reasonable request. Boeing had a say in how much time and money to spend on testing. Passengers would bear the risk of an oversight without ever knowing that someone had made that trade-off for them.

The strongest constraint I see for an individual engineer is limited access to information. Someone who reviewed only one component might never have seen the full sequence. That reduces the blame I would assign to that person. Schedule and cost pressure also mattered, but I see them as explaining the gap rather than excusing it. An engineer who recognized the gap still had a duty to document it and request a joint review. Boeing and the FAA could bring design engineers, test pilots, and training officials together before approving the change.

I would have asked airline crews to fly a simulator scenario without telling them which sensor would fail. I would record which warnings they acted on first, how long diagnosis took, and whether they could keep the airplane under control. I would also require the system to compare both sensors and prevent one persistent error from repeatedly undoing a pilot’s correction. At the regulatory level, I would require that changes to a system like MCAS reach the FAA’s certification engineers and training officials, not only its flight test team.

The earlier Lion Air crew showed that recovery was possible. Before trusting hundreds of lives to that possibility, I would want evidence that crews could do it consistently under the conditions the failure itself created.

## References

\[1\] National Transportation Safety Board. [*Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*](https://www.ntsb.gov/investigations/AccidentReports/Reports/ASR1901.pdf). ASR-19/01, 2019.

\[2\] U.S. Department of Transportation, Office of Inspector General. [*Weaknesses in FAA’s Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*](https://www.oig.dot.gov/sites/default/files/FAA%20Certification%20of%20737%20MAX%20Boeing%20II%20Final%20Report%5E2-23-2021.pdf). AV2021020, 2021.

\[3\] Cornell University. *MAE 4300, Engineers and Society*. Week 7, slides 13–20, Week 8, slides 8–15, and Week 9, slides 3–13, Fall 2026. Includes the ASME canons and Luegenbiehl and Clancy’s framework.

\[4\] H. C. Luegenbiehl and R. F. Clancy. *Global Engineering Ethics*. Butterworth-Heinemann, 2017.

[View this essay]({{ "/assets/images/Boeing737MAX/Boeing737MAX.pdf" | relative_url }}) in PDF format.
