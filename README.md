# Insider-threat-detection
## Overview
This project builds a deep learning model that learns how employees normally behave from their computer activity logs (logons, USB use, file copies, web browsing). The model reads each user's recent actions. When a user does something the model found very unlikely, the action gets a high "surprise" score. Adding up those scores gives each user a daily risk score, and days above a threshold are flagged as possible insider threats. We train and test the model on the CMU CERT Insider Threat Dataset (r4.2), a synthetic company log that includes known malicious insiders.

## Expected result
A working prototype that takes a user's activity logs and outputs a daily risk score with alerts. For a real insider in the dataset, the risk score should stay low for months and rise when the malicious activity starts.

## Dataset
We use the CMU CERT Insider Threat Dataset, version r4.2. It is a synthetic log of a company with about 1,000 employees, covering January 2010 to May 2011 and roughly 32.8 million events. It includes about 70 malicious insiders across three attack scenarios.


