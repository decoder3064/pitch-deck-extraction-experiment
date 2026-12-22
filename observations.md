# Observations

My notes from running the experiment, grouped by step.

## Reading the slides with Tesseract

**Slide 2, Problem.** Nearly perfect. It lost two spaces, which probably won't affect the answer.

**Slide 3, Solution.** I predicted it would miss the text inside the colored boxes, but it read all of it. Maybe the circles on slide 5 are the problem, or the color orange. I don't know yet. Tesseract can also lose the layout.

**Slide 4, Market validation.** I included this slide to see if the AI would confuse other companies' numbers with Airbnb's market size. Tesseract read both big numbers but got the tiny text wrong, including turning "07/16" into "07/162." It read "Craigslist" correctly in big text but as "eraigslist" in tiny text, so size seems to matter.

**Slide 5, Market size.** It missed the white numbers inside the orange circles. It also added an extra 5 next to the slide number.

**Slide 9, Competition.** Of nine competitors, it read 3 correctly (craigslist, rentobi, VRBO), garbled 4 (BedandBreakfast, Hostels, rentahome, Orbitz) and missed 2 (CouchSurfing, hotels.com). It read all four labels but lost the arrows and positions, so you can't tell which competitors are affordable or expensive.

**Slide 11, Team.** It missed the title "Team" and the slide number, but read all four people and their roles, even in tiny text. So small text isn't always a problem.

**Slide 14, Financial.** I predicted it would miss the numbers in circles. It missed $500K and 80K, and read $2M. The amount they're raising isn't in the text at all.

## Method A, text only

**Solution.** Partly correct. It got the web platform, but the three benefits came out scrambled because Tesseract read across the boxes instead of one box at a time.

**Market size.** The model told me the market was 55 million. That number wasn't in the deck. I traced it back, and the text reader had turned slide number 5 into 55, and the model treated it as the market size. So I learned to check the text going in, not just the answer coming out.

**Competitors.** It named 4 of the 9: Craigslist, BedandBreakfast.com, rentobi.com and VRBO. It fixed the garbled BedandBreakfast name.

**Team.** It got all 4 people right, and the spelling matches the slide.

**Amount raising.** It said $2M, which is the expected revenue. The right answer is $500K.

## Method B, slide images

**Solution.** It kept the pairs together because it can see the boxes, and it got the meaning of the answer.

**Market size.** It got the 2 billion but missed the 560M and 84M.

**Address.** It wrote "Site C" instead of "Ste C."

**Competitors.** It added Sabre, which isn't on the slide, and missed Orbitz. It listed AirBed & Breakfast, which isn't a competitor, and misspelled rentobi.

**Team.** It got all 4 right but spelled Blecharczyk with a z. The slide doesn't have the z.

**Amount raising.** It got the $500K because it can see inside the circles.

## Side tests

**Was it my prompt or the model?** I asked for all the market size numbers instead of "the market size," and it found all three. So it was my prompt. But it made up that the 84M includes Booking.com.

**Does the model already know the answers?** When I offered "I don't know" as an option, it said it didn't know who founded Airbnb. When I took that option away, it named all three founders, with the z in Blecharczyk. So the z likely came from its memory, and the model tends to lean towards "I don't know" when it's offered, even if it knows.

**Where did the $500K come from?** Without the slides, it said $800,000. So the $500K came from the slide, not from its memory.

## Catching mistakes

I could compare Method B's answers with the Tesseract text and check what doesn't match. That would catch Sabre and Booking.com. It would also flag the $500K, which was right, since Tesseract missed it. So a flag means a person should check, not that the answer is wrong.
