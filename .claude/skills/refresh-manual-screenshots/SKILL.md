---
name: refresh-manual-screenshots
description: Retake the Monthwise user manual screenshots in English and Croatian from a throwaway instance with made-up data. Use when screens have changed and the pictures in docs/user-manual are out of date, or when a manual chapter needs a new picture.
---

# Refresh the user manual screenshots

A documentation-only change: a `docs/` branch with no requirements document and no plan, but
still staged changes for review, an approved commit message and a pull request
([CONTRIBUTING.md](../../../CONTRIBUTING.md#feature-requirements)). The last refresh was
`docs(user-manual): refresh screenshots in English and Croatian` (#77).

## 1. Branch and list what is out of date

- `git fetch origin && git switch -c docs/manual-screenshots origin/main` (or another
  `docs/<short-name>`).
- The pictures are `docs/user-manual/images/*.jpg` (English) and
  `docs/user-manual/images/hr/*.jpg` (Croatian), with the same file names, used by
  `docs/user-manual/index.html` and `docs/user-manual/hr/index.html`.
- Compare each picture with the current screens and list the ones that changed (new menu items,
  tiles, fields, screens). A chapter without a picture can get one: one `<figure>` line in both
  `index.html` files, with the same caption style.

## 2. Run a throwaway instance with made-up data

- Never use UAT, production or any real data, and never copy their database.
- Run the current `main` as its own instance on a free port (for example the release image with
  its own Compose project, database volume and secrets, or the dev setup from `README.md` with its
  own database). Create a first user with the instance's setup code.
- Fill it with made-up data through the screens or the API so every pictured screen has realistic
  content: accounts, inputs, bills (paid, due and overdue), expenses, cards with installments and
  a revolving card, loans, shared costs, lendings. Amounts in EUR, names made up.
- For the Croatian pictures switch the language to Croatian and use Croatian names, as the
  existing pictures do (Tekući račun, Pričuva, Struja, …).

## 3. Take the pictures

- Keep the size and look of the existing pictures: desktop 1360 px wide (taller where the screen
  is long, like `month.jpg`), the phone picture `mobile-dashboard.jpg` 780 × 1688 (390 × 844 at
  2×), JPEG.
- Use the same month and data for the English and Croatian picture of a screen.
- Look at every picture before staging it: no real names, no error messages, no empty screens
  that should show data, and the signed-in user at the bottom of the menu.

## 4. Review, commit, pull request

- Remove the throwaway instance and its data volume.
- Stage the pictures and any `index.html` change. Show the user a few samples and the list of
  retaken pictures, and propose the message, for example
  `docs(user-manual): refresh screenshots in English and Croatian`.
- After the user approves the message: commit, push, open the pull request.
