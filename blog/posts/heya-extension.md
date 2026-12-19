---
title: Asking AI from the address bar with Heya
date: 2026-12-19
description: I missed typing questions in the address bar, so I built a small extension for it
---

![Chrome's address bar with "how can I exit vim?" typed after the Hey keyword, ready to ask ChatGPT.](/images/heya-extension/heya-prompt.png)

I like small tools, the kind that shave a few seconds off something you do all day long. A few seconds and a few clicks sound like nothing, but they add up, and I'd rather spend them on something else.

Good ones are hard to find, though. So many start out fixing one everyday annoyance and end up bloated, with more settings than I'll ever open or need. I want the ones that solve a single problem, solve it very well, and get out of your way.

For many folks, me included, AI has become a natural replacement for Google. You ask, and it gets straight to the point (well, not always, but you get what I mean). No more endless paging, no more misclicking on SEO-optimized pages trying to fool me into buying something I didn't know I needed. I ask a question and get an answer, and if I want to know more, I ask again.

But I missed the convenience of typing a question right in the address bar. With AI, I had to open a tab, go to the site, wait for it to load, click the message box, and then, finally, type.

So I built [Heya](https://github.com/arobsn/heya), a Chrome extension that brings that back. You ask from the address bar and the question goes straight to your favorite assistant, no click-wait-click ceremony.

## Just say hey

Type `hey`, press <kbd>Space</kbd>, write your question and hit <kbd>Enter</kbd>. It goes to your default assistant, whichever one you picked in the popup.

If you want a different one just this once, mention it first:

```
hey @claude how do I center a div
```

It works with ChatGPT, Claude, Gemini, Grok, Perplexity, Lumo and Google's AI Mode. And if you'd rather keep the current page open, <kbd>Ctrl/Cmd</kbd>+<kbd>Enter</kbd> asks in a new tab.

## When a link isn't enough

With ChatGPT, Perplexity and Google, the trick is simple: they accept the question in the URL, as in `chatgpt.com/?q=...`, so all Heya has to do is open a link.

The others don't make it that easy. Gemini ignores `?q=` altogether. Claude and Grok accept it, but grudgingly: one hides your question behind a "Use caution" warning, the other asks if you're sure you want to send it. Those are exactly the extra clicks I was trying to get rid of.

So for those, Heya does the typing. It opens the chat page, waits for the message box to appear, then types your question and sends it.

Typing into a page takes permission, of course. Heya asks the first time you need it, once per site, and only ever types into tabs it opened for your question.

## Privacy

There's no backend, no analytics, no tracking and no account, and I have no plans to add any of it. Your question goes from your browser to the assistant you chose, and that's it. Heya has no access to any site when you install it, and you can take back whatever you grant in `chrome://extensions`.

The one exception is optional. Heya can suggest how your question might end, but to do that it has to send what you type after `hey` to Google's suggestion service. That's why it's off until you turn it on.

## Try it

Heya is [on the Chrome Web Store](https://chromewebstore.google.com/detail/heya-%E2%80%94-ask-ai-from-your-a/cjkofifaafcegnnihaceocfieincpamo).

As usual, it's open source and under the MIT license. If it saves you a few seconds, [leave a star on GitHub](https://github.com/arobsn/heya). And if your favorite assistant is missing, come add it! Most of the time it takes a single entry in [`src/assistants.ts`](https://github.com/arobsn/heya/blob/HEAD/src/assistants.ts), plus a line in the manifest when Heya has to do the typing. PRs and issues are welcome. ;)
