🇮🇹 [Versione italiana](Gestione-Notizie) · [Back to the overview](Management-App)

# News

Each [network](Management-Networks) has its own **news feed**. Players read the stories in the [web app](Web-News) while they are active, between their start and end time. On this screen the organisers write and schedule the stories.

A story needs a network and a character as author, so first create the [networks](Management-Networks) and the [players and characters](Management-Players-and-Characters). Open the screen with **News** in the navigation list.

![The News screen](images/en/news-1-list.png)

## The controls

### News (left)

| Control | What it does |
| --- | --- |
| **Network** | Choose the network whose stories you want to see. Disabled networks are listed too and marked, so their stories can still be read. |
| **Active at** | Shows only the stories active at the date and time chosen below it (now, by default). Click **Show** after changing the date or time. |
| **All stories** | Shows every story of the network. |
| Time zone note | All times are shown and typed in the computer's time zone, named here. |
| Story list | 50 stories per page, latest start first, each with start, end, title, author and status: **Scheduled** (not started yet), **Active** or **Expired**. Click one to read it. |
| **Previous** / **Next** | Moves between pages. |
| **New** | Writes a new story. |
| **Edit** | Changes the selected story. |
| **Media library** | Opens the [Media library](Management-Media-Library), the pictures and videos that stories can show. |

### Story (right)

The selected story: title, author, network, start and end, status, hacking difficulty, who saved it last, and the text as players will see it. Videos are shown as a play symbol with their name and settings; the app does not play them.

## Write a new story

1. Choose the network in **Network** (optional: you can also choose it in the dialog).
2. Click **New**. The New story dialog opens.

   ![The New story dialog](images/en/news-2-new.png)

3. Choose the **Network**. Only enabled networks can be chosen.
4. Under **Author**, type part of a character's name or number and click **Search**. Click the character in the results, then **Set as author**.
5. Type the **Title** (up to 128 characters).
6. Choose the **Start** and **End** date and time. The story is visible from the start up to the end. The end must be after the start.
7. **Hacking difficulty** is a whole number from 1 up: how hard it is for characters to hack the story in the game. Leave 1 if you do not use it.
8. Scroll down and type the **Text** (see [Writing formatted text](#writing-formatted-text)).

   ![The text of the story and its preview](images/en/news-3-new-bottom.png)

9. Check the **Preview** on the right, then click **Save**.

If something is wrong, the dialog shows the error and stays open. Saving again never creates the same story twice.

## Change a story

1. Select the story in the list.
2. Click **Edit**.

   ![The Edit story dialog](images/en/news-4-edit.png)

3. Change what you need and click **Save**.

A changed story becomes [unread](Web-News#read-and-unread-stories) again for every player, also after a small correction.

A story keeps its network and author even if they were disabled or archived later. If someone else saved the same story while you were editing it, the dialog tells you and keeps what you typed: clicking **Save** again replaces their change.

## Writing formatted text

The text of stories, [messages](Management-Messages) and [datapad](Management-Datapads) files uses the same editor. Above the text box there are these buttons:

| Button | What it does |
| --- | --- |
| **Bold** | Makes the text **bold**. In the text it appears as `**text**`. |
| **Italic** | Makes the text *italic*: `*text*`. |
| **Heading** | Turns the line into a heading: `## Heading`. |
| **Bulleted list** | Starts a list with dots: `- item`. |
| **Numbered list** | Starts a numbered list: `1. item`. |
| **Insert picture or video** | Opens the [Media library](Management-Media-Library#insert-a-picture-or-video) to add a picture or video to the text. |

Select some text first to format it, or click a button and type. Click the same button again to take the formatting away. Bold and italic can go together: making part of an italic phrase bold keeps it italic too. You can also type the symbols yourself; this kind of text is called *Markdown*. The **Preview** shows the result as you type.

Some rules:

- The text can be up to 10,000 characters.
- It can show up to 10 pictures and videos, all from the Media library. The counter under the text box shows how many are used.
- Web links and HTML code are shown as plain text: they never open.
