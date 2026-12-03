# Git Lab 2 – Team Collaboration

A hands-on team project for practicing collaboration with Git and GitHub, including a branching model, merging, and conflict resolution.

## Team Members
- Mariam
- Manar
- Zeinab

## Lab Objectives
- Push the project to GitHub
- Create multiple branches using a clear branching model
- Merge branches and resolve conflicts
- Try SourceTree

## Branching Model

| Branch      | Purpose                          |
|-------------|----------------------------------|
| `main`      | Stable, final version            |
| `develop`   | Integration of features          |
| `feature/*` | One branch per feature           |

## Workflow

1. Clone the repository:
   ```bash
   git clone https://github.com/username/repo.git
   cd repo
   ```
2. Create a new feature branch:
   ```bash
   git checkout develop
   git checkout -b feature/feature-name
   ```
3. Commit and push your changes:
   ```bash
   git add .
   git commit -m "Describe your change"
   git push -u origin feature/feature-name
   ```
4. Merge into `develop`:
   ```bash
   git checkout develop
   git merge feature/feature-name
   ```

## Resolving Conflicts

When a merge conflict occurs:
1. Open the file and look for the markers `<<<<<<<`, `=======`, and `>>>>>>>`
2. Keep the correct code, or combine both versions manually
3. Remove the markers, then run:
   ```bash
   git add .
   git commit
   ```

## Tools Used
- Git
- GitHub
- SourceTree

## License
MIT
