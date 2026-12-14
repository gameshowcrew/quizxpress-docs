# The keypad and buzzer registration screen

The registration screen finds out which keypads or buzzers take part in the quiz. Every player presses a key to register, so QuizXpress Live knows how many players there are. It needs that number to end a question as soon as everyone has answered.

There are three versions of the registration screen:

- The grid, for up to 150 keypads.
- The counter, for more than 150 keypads.
- The Sony buzzer assignment carousel.

Players with a phone or tablet are registered when they join; with a profile picture, it is shown on their tile.

## The grid: up to 150 keypads

Each keypad has its own number, which QuizXpress Live uses to identify the player (for example keypad 1: Team 1). When up to 150 keypads are configured on the [Buzzers tab](../../setup/configuring-your-hardware-the-buzzers-tab-page.md) of Quiz Setup, a grid with all keypad numbers is shown.

When a key is pressed on a keypad, a tick mark appears in the grid at its number.

The button at the bottom of the screen starts the quiz. The screenshots show the screen before anyone has registered and after everybody has registered.

| ![](../../assets/images/image404.webp){ loading=lazy } | ![](../../assets/images/image405.webp){ loading=lazy } |
|---|---|

## The counter: more than 150 keypads

With more than 150 keypads, a grid becomes hard to read. QuizXpress Live then shows a counter with the number of registered keypads instead. The button at the bottom of the screen starts the quiz.

## Sony buzzer assignment screen

A Sony buzzer has no number of its own, so the team names you enter in Quiz Setup cannot be linked to a buzzer in advance. The assignment screen solves this: it shows the team names one by one in a carousel, and when a team sees its name at the front, it presses its buzzer to register.

![](../../assets/images/image403.webp){ width="605" loading=lazy }

At the bottom are two buttons: the round arrow resets the assignment so it starts over, and the button on the right starts the quiz.

With ‘Anonymous Teams’ ticked on the [Teams tab](../../setup/setting-up-teams-the-teams-tab-page.md) of Quiz Setup, the Sony buzzers use the grid or the counter instead.

## Keys

| Key | What it does |
|---|---|
| Space, Enter, B or PageDown | Starts the quiz. |
| Esc or F5 | Resets the registration, so everyone can register again. |
| F1 | Registers all keypads configured in Quiz Setup at once, useful for testing. |

## When the registration screen is skipped

The registration screen is not shown:

- when ‘Automatically register all configured keypads and skip the registration screen’ is ticked on the [Advanced tab](../../setup/other-settings-the-advanced-tab-page.md#automatically-register-all-configured-keypads-and-skip-the-registration-screen) of Quiz Setup;
- with the Keyboard and Game Port buzzer systems, which have a fixed assignment;
- in headless mode, and with a paper-based skin.

In these cases all configured keypads are registered automatically.
