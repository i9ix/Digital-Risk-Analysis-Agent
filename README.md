# Digital Risk Analysis Agent

**AI-powered phishing and digital risk detection for Arabic messages and URLs.**

## Overview
Phishing and online fraud are hard to spot, and manual analysis takes time and security knowledge. This agent analyzes a message or URL, assesses its risk, explains the evidence and recommends what to do.

## Tech Stack
- Python
- [Ollama](https://ollama.com) with the `aya` model (runs locally)
- Regex-based security rules

## How to Run
Install Python and Ollama, then download this repository and run:

```bash
ollama pull aya
pip install -r requirements.txt
python main.py
```

## Workflow
1. The user submits a message or URL.
2. Regex rules flag suspicious patterns.
3. The AI model analyzes the content.
4. A structured report is generated.
5. The user reviews it and makes the final decision.

## Risk Classification
| Level | Description |
|---|---|
| High | Serious or multiple suspicious indicators |
| Medium | Some indicators that need verification |
| Low | No significant indicators |

## Example Test Cases
| Input | Result |
|---|---|
| Urgent message with an insecure URL | High |
| Privacy update with a link, no explicit data request | Medium |
| Normal reminder, no links or data requests | Low |

## Security and Limitations
- Remove sensitive information before submitting.
- The tool does not open links, reply to messages or delete content.
- AI results may be wrong and are not a definitive security verdict.
- Tested on a small set of scenarios only.

## Future Improvements
- Expand the test dataset and improve accuracy.
- Add URL reputation checking.
- Build a user-friendly interface.
- Support more languages.

## Author
Wasayf Alharbi

*Developed for educational and cybersecurity awareness purposes.*

## Screenshots
![High risk](screenshots/High%20risk.jpeg)
![Medium risk](screenshots/Medium%20risk.jpeg)
![Low risk](screenshots/Low%20risk.jpeg)
