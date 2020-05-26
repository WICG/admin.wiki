If a group takes an incubation, but decides not to take the repository, then it's prudent to archive the repository. 

1. Make sure the "intent to migrate" is filled out. If not, act shocked and deeply DEEPLY offended.
1. Make sure all issues are closed or "transfer" them (i.e., ask the repo owner what they want to do with them). 
1. Disable Github pages via the repo settings. If the repo has a gh-pages branch, you might need to merge into "master" and kill the gh-pages branch. 
1. Make sure the README points to the new home. 
1. Make sure the repository header info also says that repo has moved. 
1. Make a new directory in wicg.github.io - and copy over an existing index.html.
1. Replace the redirect code in index.html file
1. `git push` all that up to wicg.github.io. 
1. Update the [WICG Tracking sheet](https://docs.google.com/spreadsheets/d/1K2EtkvKXMDk_h2goR34uMIWmw1LfPhIi-QAJHcQBP_4/edit?usp=sharing) 
1. Check [biblio.js](https://github.com/WICG/admin/blob/gh-pages/biblio.json) - remove entry for spec if there. 