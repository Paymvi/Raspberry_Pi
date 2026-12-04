# SSH Keys, Explained Simply

## The idea: a padlock and its key

When you make an SSH key, your computer creates **two files that belong together**:

| File | Think of it as | Can you share it? |
|---|---|---|
| `id_ed25519.pub` | 🔒 A **padlock** | ✅ Yes. Give it to anyone. |
| `id_ed25519` | 🔑 The **only key** that opens that padlock | ❌ Never. It stays on your computer. |

## How GitHub uses it

1. **Once:** You give GitHub your padlock (paste the `.pub` file into GitHub → Settings → SSH and GPG keys).
2. **Every time you `git push`:** GitHub asks, "Is this really you? Prove it."
3. Your computer uses its key to answer, **without ever sending the key itself**.
4. GitHub sees that the answer matches your padlock and lets you in. No password needed.

## Why it's safe

- Your key **never leaves your computer**, so nobody can steal it on the way.
- If someone stole your padlock from GitHub, it would be **useless** to them. A padlock can't open anything.
- Each computer gets **its own** key. If you lose one computer, you delete its padlock on GitHub, and your other computers keep working.

## The one rule

> **Never share the file without `.pub`.**
> Don't paste it, email it, or upload it anywhere.

## Where they are on this Pi

```
~/.ssh/id_ed25519       ← the key (keep secret)
~/.ssh/id_ed25519.pub   ← the padlock (give to GitHub)
```

To see the padlock so you can copy it:

```
cat ~/.ssh/id_ed25519.pub
```
