## Good Bug Reports Start As Github Issues

Bug reports should be entered as a Github Issue with the title "BUG: [description]" and include just three elements:

1. **what you expected to see / tried to do**
2. **what you saw instead (w/ screenshots)**
3. **detailed steps to reproduce the bug**

Additionally, you can provide:

4. a **workaround** you found to get around the bug
5. how **critical** the bug is to your workflow

>[!TIP]
> It is most important to provide (3) **detailed steps** to **reproduce the bug**. Secondarily, the **screen shot** of the bug (**camera phone pictures** is OK too) along with any **error messages** seen. 

If you want to be an excellent bug reporter, **stick to the first three items**. It is enough to provide the steps to reproduce the bug and describe what you expected to happen instead. 

If you want to be a super-awesome bug reporter, **create the issue yourself in the repo**. This is where they should go; the person who takes on the issue may rename or reformat it, but you have saved them the trouble of transcribing your verbal report or copy/pasting bits of text from another source. 

## Stuff that Can Be Added as Commentary to Original Issue

The bug report itself should be the main text of the Github Issue you have filed, following the guidelines above. 

For everything else, you can add it as a comment to the issue. I know it's exciting to be part of the forensic process and solve mysteries, so add these as a comment:

1. **Adding unnecessary detail unrelated to the bug** - If you provide information that's NOT STRICTLY RELEVANT to reproducing the bug, _KEEP IT SEPARATE_ from the bug report itself. That way, we don't end up trying to relate that information to the debugging context as we try to understand the report when it has nothing to do with it.

2. **Speculating about causes of the bug** - Even if you are an experienced programmer, keep this speculation to yourself. Don't put it in the bug report. You are likely to be wrong and send people on a wild goose chase that wastes time. It's fine to put it in the comments, but again this takes time to address by developers. 

## Stuff That You Should Never Do

Do your best not to commit these bug reporting sins!

1. **Describing the bug without providing any other information** - Telling us "there is a bug in the program" without any information doesn't help. You are the only one who can tell us **where it is**. 

2. **Not capturing visual evidence of the bug** - Share a screenshot with us, so when you describe the bug _we can see what you are talking about_. If there are any error messages, _copy the complete error text_ because it contains information that you may not understand but will _save us considerable time_. **Use your camera phone to take a snapshot** if you don't want to hassle with screenshots. Don't summarize or paraphrase. Capture as much as the output as you can, because what you _think_ is the important error might not be the _source_ of it.

3. **Not providing specific steps to reproduce the bug** - Provide the name of the app, the files you loaded, the buttons you pressed to get to the error state, the webpage link or screen dialog. _Confirm that these steps work_ before you send them.



