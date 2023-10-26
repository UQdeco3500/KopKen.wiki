# This page consists of:

* Ethical Disclaimer Template
* Risk Matrix
* Mitigation Strategy and Future Mitigation Plan

## Ethical Disclaimer Template
To assess ethical concerns that rise from the usage of our product, we have utilized the [Ethical Disclaimer Template](https://www.ethicsfordesigners.com/tools-1/ethical-disclaimer) as follows:
![image](https://github.com/UQdeco3500/KopKen/assets/71297383/bfb629f7-b0a4-4220-b07f-c25bbd523e2b)

## Risk Matrix 
We also created a Risk Matrix to assess and prioritize risks based on their likelihood and impact.
Briefly, there are four columns in our matrix, each attributed to the risk, likelihood, impact and risk rating:
* Likelihood refers to the probability or chance of a specific risk event or issue occurring. It assesses how often or how likely it is for the risk to materialize. 
* Impact relates to the extent of the consequences or effects that would result if a risk event were to happen. It evaluates the severity or significance of the outcome. 
* Risk rating is a numerical or qualitative assessment of the overall risk associated with a specific issue or risk event. It is determined by combining the likelihood and impact assessments. Various methods can be used to calculate risk ratings, but one common approach is to multiply the likelihood rating by the impact rating. A high risk rating indicates a more critical risk that requires immediate attention, while a low risk rating suggests a less urgent concern.

| Issue                                                  | Likelihood   | Impact    | Risk Rating |
| -------------------------------------------------------- | ------------ | --------- | ----------- |
| Defining memory ownership and control over access      | Medium       | Medium    | Medium      |
|                                                        |              |           |             |
| Real-time location sharing misuse                      | Low          | High      | Medium      |
|                                                        |              |           |             |
| Inappropriate artifacts being shared                   | Medium       | Low       | Low         |
|                                                        |              |           |             |
| Ensuring user privacy and data protection               | Low          | High      | Medium      |
|                                                        |              |           |             |
| Allowing users to manage shared memories and data       | Low          | Medium    | Low         |
|                                                        |              |           |             |
| Artifacts being shared beyond the intended user group  | Low          | Medium    | Low         |

## Mitigation Strategy
On week 8, we brainstormed our mitigation plan, as seen on the whiteboard below:
![whiteboard](https://github.com/UQdeco3500/KopKen/assets/71297383/39334d83-10fc-46c4-a9cc-59e7205ef016)

From this activity, combined with the risk matrix, we set out our current and future implementation to minimize ethical risks. The list below is sorted based on their risk ratings:
1. Issue: Defining memory ownership and control over access.
>Current Mitigation Strategy: Clearly define user ownership of shared memories and the right to control who can access and recreate them.

2. Issue: Real-time location sharing misuse potentially leading to stalking.
>Current Mitigation Strategy: Enable users to safeguard themselves by providing an option to activate "ghost mode," which turns off real-time location sharing.

3. Issue: Allowing users to manage shared memories and data.
>Current Mitigation Strategy: Provide users with the ability to delete all of their shared memories and data and establish clear data retention and deletion policies.

>Future Mitigation Plan: Provide users with the ability to delete only the selected shared memories and data.

4. Issue: Inappropriate artefacts being shared with unrelated users.
>Current Mitigation Strategy: Giving users the control to choose either they want to share contents or not via Ghost mode.

>Future Mitigation Plan: Allow users to selectively choose which artifacts to share and with whom.

5. Issue: Ensuring user privacy and data protection.
>Current Mitigation Strategy: Storing all artifacts locally rather than on a backend server to ensure that users have complete control over their data.

>Future Mitigation Plan: Obtaining informed consent for memory sharing through user agreements.

6. Issue: Artifacts being shared beyond the intended user group.
>Future Mitigation Plan: Implement a notification system that alerts users when their artifacts are captured via screenshots and subsequently shared with unauthorized parties.
