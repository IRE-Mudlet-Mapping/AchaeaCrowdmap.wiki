When a new Pull Request is submitted these are the things we review.<br>
Items in ***BOLD** are automatically checked by 'danger' when a new pull request is opened.

1. Layout of rooms (if any added/deleted or rooms moved around)

1. Checking new/changed rooms for locked exits or locked doors (prevents pathing)

1. ***Wormholes should be defaulted to LOCKED.**

1. ***Make sure all AREAS are UNLOCKED by default.**

1. ***Making sure stockroom exits are deleted for shops (Use ALAIS "deleted known stockrooms")**

1. ***Verifying that special exits that should have been deleted with certain parts of the code do not get left in (this is mainly for wings as there are problems from time to time where they persist by accident. Check with alias SPE LIST SAY DUAN**

1. ***Room marks. Personal room marks are maintained when the map is updated, so it is recommended to either not use them if you are a mapper or do any mapping edits in a different profile that doesn't currently have any room marks. The following link is what is currently enforced via danger checks, any new marks will have to be discussed and approved by the reviewers.**

[Approved Room Marks](https://github.com/IRE-Mudlet-Mapping/AchaeaCrowdmap/blob/development/danger/rules/allowed_room_marks.yaml)