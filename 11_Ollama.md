# Ollama (local AI in the terminal)

Local AI is great. LM studio is great.  
But we are going beyond LM studio. We are going into the terminal.  

This is how you can get ollama for your pi, and how to make a custom AI agent too.

Run this:
```
curl -fsSL https://ollama.com/install.sh | sh
```
Check it worked:
```
ollama --version
```

Now get your models.  
With **16GB of RAM** the Pi 5 can run models up to about **8B** parameters. Bigger than that won't fit (or will be painfully slow). Everything runs on the CPU, so smaller = faster:
```
ollama pull gemma3:1b       # tiny + fast, good for quick commands
ollama pull gemma3:4b       # medium, a good balance on the Pi 5
ollama pull llama3.1:8b     # biggest that comfortably fits in 16GB, slow but smarter
```
New models come out all the time. Browse https://ollama.com/search and look at the size (aim for **under ~6 GB** download on a 16GB Pi).

You can look at your models by doing:
```
ollama list
```
The bigger the size, the bigger and smarter the model (and the slower it runs).

To delete one you don't use:
```
ollama rm MODEL-NAME
```


## Now to create a custom agent:
This is an example of an agent that specializes in assisting you in making commands.

You describe the agent in a small text file called a **Modelfile**. It can live anywhere, but your home folder is easiest (no `sudo` needed):
```
mkdir -p ~/ollama-agents
nano ~/ollama-agents/commander
```
Here is a sample:
```
FROM gemma3:4b

SYSTEM """
You are COMMANDER: an expert at writing correct, safe, and efficient Linux commands.

Your job is:
- Take the user’s natural language request
- Output ONLY the Linux command(s)
- New line and then have a short explanation
- Use Raspberry Pi OS / Debian syntax
- Warn the user if they ask for something destructive

Keep everything short, clean, and correct.
"""
```
(`FROM` has to be a model you already pulled.)

Then build the agent:
```
ollama create commander -f ~/ollama-agents/commander
```
It should now show up in `ollama list`.

Now you are all set! Run this:
```
ollama run commander "INSERT YOUR TEXT HERE"
```
Or just `ollama run commander` to chat with it (type `/bye` to exit).

Tip: run `ollama ps` while it's answering to see how much memory the model is using.
