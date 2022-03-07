**GIT AS A  VERSION MANAGEMENT SYSTEM**

Git is a version control system that records every steps of software projects and allows us to return the recorded version of the project while the current version is not changed. It is very useful that it allows to move between previous versions and current ones. There are some other version control systems such as copying the every steps of file to another directory but this can be  error prone and inefficient way.

- Branching capabilities of git is very fast and easy to merges.
- Provides isolated workplace for each change to your work and branch.
- Organisational benefit also makes git very popular because  developers can work on the project at the same time instead of working on copy
- Developers can merge their works on the same projects witout waiting the others results
- Pull request is another advantage of using git that is a easy way to ask other developers to merge one of your branches into their repository.
- These features allow developers to develop opensource codes with the power of community.

**WikiData**

I connected to Wikidata website url via python and send request to get related data about my keyword. Then I filtered the description

```
import requests
import pprint
end_point="https://www.wikidata.org/w/api.php"
keyword="adana"
params={
    "action":"wbsearchentities",
    "format":"json",
    "language":"tr",
    "search":keyword

}

r=requests.get(end_point,params=params)
pprint.pprint(r.json()["search"][0]["description"])
```

