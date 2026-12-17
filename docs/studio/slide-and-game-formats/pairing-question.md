# Pairing question

In a Pairing Question, players match text labels to images (e.g., countries to flags or brands to logos). This looks as follows on the mobile buzzer:

| ![](../../assets/images/image46.webp){ width="159" loading=lazy } | ![](../../assets/images/image47.webp){ width="161" loading=lazy } | ![](../../assets/images/image48.webp){ width="160" loading=lazy } |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------|

To create this type of question, select a template with at least *three* image placeholders and set the question type to ‘Pairing Question’. Then assign the appropriate labels to each image:

![](../../assets/images/image49.webp){ loading=lazy }

Alternatively, you can use the Quiz Wizard.

![](../../assets/images/image50.webp){ width="390" loading=lazy }

Then fill in the labels and select the matching pictures:

![](../../assets/images/image51.webp){ width="390" loading=lazy }

Click **Next** and complete the Wizard to create the pairing question.

## Hotspot questions

With this type of question, the player must mark a spot (or multiple spots) on a picture, and the answer is correct when that spot (or spots) falls within the region marked as correct by the quiz designer.

For example, if we want the players to find France on a map, we pick a template with a single picture:

![](../../assets/images/image52.webp){ width="602" loading=lazy }

Set the input type to ‘Hotspot’:

![](../../assets/images/image53.webp){ width="251" loading=lazy }

Then, put an image of a map in the picture placeholder, and edit the hotspot region(s) with the **Hotspot Editor** (right click the picture and select **Edit Hotspots**):

![](../../assets/images/image54.webp){ loading=lazy }Now mark the area that makes the correct answer (here in red). Supported region shapes include rectangular, elliptical, and free-form areas.

Multiple correct regions can be defined:![](../../assets/images/image55.webp){ width="602" loading=lazy }

For multiple regions it looks like this in the Smart Buzzer app:

![](../../assets/images/image56.webp){ width="185" loading=lazy }

On the quiz screen the picture will reveal the correct answer like:

![](../../assets/images/image57.webp){ loading=lazy }

### Scoring with multiple hotspots

When a picture has more than one hotspot, the ‘Hotspot evaluation’ property of the slide sets how the markers of a player are judged:

- **‘Partial match’** (the default): players get points for the part of the hotspots they found. With four hotspots and 100 points, finding two of them gives 50 points. A hotspot counts only once, however many markers are placed in it.
- **‘Exact match’**: players get the points only when they find every hotspot, without a marker anywhere else. Anything less gives no points.
- **‘Right minus wrong’**: players get points for the hotspots they found, and every wrong marker takes one found hotspot away again. With four hotspots and 100 points, three found and one wrong marker gives 50 points. Leaving out a doubtful answer costs nothing, guessing does. A second marker in the same hotspot counts as wrong.

The Quiz Wizard offers the same choice on its hotspot page, as soon as two or more hotspots are drawn.

!!! note

    With ‘Partial match’, a player who places more markers than there are hotspots gets a lower score (to prevent wild guessing with a lot of markers).

!!! tip

    For a question such as “tap all 4 mammals” with ten pictures, use ‘Right minus wrong’. With ‘Partial match’ a player who marks all ten pictures still gets 40 of the 100 points; with ‘Right minus wrong’ that gives nothing.

With a single hotspot, players place one marker and all settings judge it the same way.
