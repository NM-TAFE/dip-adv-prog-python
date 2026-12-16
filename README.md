# Advanced Programming in Python

Class demos, activities and resources for the Advanced Diploma programming classes at North Metropolitan TAFE.

Browse the sessions on the [class website](https://nm-tafe.github.io/dip-adv-prog-python/).

Much of this code is written live in class, so it may not be perfect or fully documented. See Canvas for the latest course information.

## What's in This Repository

| Folder                                             | Contents                                                   |
| -------------------------------------------------- | ---------------------------------------------------------- |
| [`week2`](week2)                                   | Arrays, stacks and linked lists                            |
| [`week3`](week3)                                   | Hashing and hash tables                                    |
| [`week4`](week4)                                   | Sorting algorithms and dunder methods                      |
| [`week5`](week5)                                   | Searching: linear, binary, breadth-first and depth-first   |
| [`week6`](week6)                                   | Binary trees and graphs                                    |
| [`week7`](week7)                                   | Debugging, logging and testing                             |
| [`week8`](week8)                                   | Design patterns, decorators, generators and async          |
| [`week9`](week9)                                   | Starting the Django Notifier app, and ML model optimisation |
| [`week11`](week11)                                 | Flask app using the NASA API                               |
| [`week12`](week12)                                 | Django templates, dashboards and CSV uploads               |
| [`week13`](week13)                                 | Deploying a Flask app to a Proxmox server                  |
| [`notifier-app`](notifier-app)                     | The Django Notifier app                                    |
| [`resources`](resources)                           | Cheat sheets, server setup guides and sample files         |
| [`Project Kick Off`](resources/Project%20Kick%20Off) | Final project specification and GitHub templates         |

Each class has its own branch, named by year and semester (e.g. `2026S2`). Use the branch for **your** class wherever you see `<BRANCH_NAME>` below.

## Get Your Own Copy

1. Open the [class repository](https://github.com/NM-TAFE/dip-adv-prog-python) and click **Fork**. Untick **Copy the `main` branch only**.

2. Clone your fork:

   ```bash
   git clone https://github.com/YOUR_USERNAME/dip-adv-prog-python.git
   cd dip-adv-prog-python
   ```

3. Add the class repository as `upstream`:

   ```bash
   git remote add upstream https://github.com/NM-TAFE/dip-adv-prog-python.git
   git fetch upstream
   ```

4. Create your own working branch from your class branch:

   ```bash
   git switch --no-track -c your-branch-name upstream/<BRANCH_NAME>
   ```

Already cloned under the old name, `diploma-adv-prog-python`? Update the link with:

```bash
git remote set-url upstream https://github.com/NM-TAFE/dip-adv-prog-python.git
```

## Get Each Week's Updates

Commit your own work first, then merge in the latest class content:

```bash
git switch your-branch-name
git fetch upstream
git merge upstream/<BRANCH_NAME>
```

If Git reports a conflict, open the listed files, fix them, then finish the merge:

```bash
git add <file>
git commit
```

## Run the Code

Create and activate a virtual environment in the repository folder:

```bash
python -m venv .venv
source .venv/bin/activate    # macOS or Linux
.venv\Scripts\activate       # Windows
```

Run each script from its own folder so its imports work:

```bash
cd week5
python main.py
```

If a folder has a `requirements.txt`, install it first with `pip install -r requirements.txt`. For example, to run the Notifier app:

```bash
cd notifier-app
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open <http://127.0.0.1:8000/dashboard/>.

## License

Released under [CC0 1.0 Universal](LICENSE).
