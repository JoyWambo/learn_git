# Learn Git 📘

This project is a hands-on exercise designed to help understand and practice essential Git commands and workflows. It walks through file creation, staging, committing, configuration, and basic repository management.

## Repository

**GitHub Link:** [https://github.com/JoyWambo/learn_git.git](https://github.com/JoyWambo/learn_git.git)

---

## Getting Started

To get started, follow these steps in your terminal:

```bash
# Create and enter the project folder
mkdir learn_git
cd learn_git

# Create a file
touch third.txt

# Initialize Git
git init

# Stage and commit
git add third.txt
git commit -m "adding third.txt"

# View commit history
git log

# Add another file
touch fourth.txt
git add fourth.txt
git commit -m "adding fourth.txt"

# Remove a file
rm third.txt
git add .
git commit -m "removing third.txt"

# View updated commit history
git log

# Update global Git configuration
git config --global core.pager cat
git config --global --list
```

---

## Features & User Flow

- **File Tracking:** Create, stage, and commit files to understand Git’s version control.
- **Commit History:** Use `git log` to explore your commit timeline.
- **Configuration:** Customize Git behavior with global settings.
- **Cleanup Workflow:** Practice removing files and tracking changes.
- **Command Familiarity:** Reinforce Git syntax and command structure.

---

## Contributing

Contributions are welcome! If you'd like to improve the instructions, add examples, or expand the project:

1. Fork the repository
2. Create a new branch (`git checkout -b feature-name`)
3. Make your changes
4. Commit and push (`git commit -m "your message"`)
5. Open a pull request

---

## License

This project is licensed under the MIT License. You’re free to use, modify, and distribute it with attribution.

---

## Acknowledgments

Thanks to the open source community and Git documentation for making learning version control accessible. Special appreciation to educators and developers who share their workflows and wisdom.
