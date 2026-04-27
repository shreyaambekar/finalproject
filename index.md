---
# Do not edit the text between these lines!
layout: default
---

# Leveraging Student Profiles to Optimize Study Groups

## Shreya Ambekar

Introduction:

This analysis evaluated the logistical feasibility of implementing Double-Targeted Study Groups, which is a system that pairs students based on both their prior programming experience and their academic major. The investigation was inspired to help beginner and intermediate students with not much prior coding or computer science experience to find a group of like-minded peers and ease anxiety relating to a lack of experience that often arises when approaching UTAs and/or the professor(s).

The core of the analysis utilized three distinct visualizations to map the student landscape. A distribution analysis confirmed that the class is predominantly composed of beginners, creating a high-priority stakeholder group. A relational mapping identified significant clusters of students within specific departments, such as Economics and Psychology, who share the same experience tier. Finally, a categorical comparison of graduation years revealed that most participants are underclassmen, suggesting that seniority could serve as an additional matching factor to increase student comfort.

To prove the logic was actionable, a custom helper function, get_targeted_group, was developed to filter the student dataset. By integrating this helper with additional utilities, the analysis successfully generated a series of groups. This demonstrated that while the majority of the class can be matched into highly specific, major-aligned units, a flexible fallback strategy is required for students in smaller majors to ensure every student is placed in a helpful peer-support network.

Graph 1: 

<img src="finalproject/static/imgs/priorexp.png" alt="Prior Experience Graph."  width="800"/>

This bar chart illustrates the significant difference in programming backgrounds across the students in the section. The data shows a large concentration of students in the "None to less than one month" category, while higher experience tiers like "Over 2 years" contain a very small fraction of the class. This visual confirms that the primary need for the course is to support absolute beginners and some intermediates, justifying the creation of study groups that prevent newcomers from feeling overwhelmed by more experienced peers.

Graph 2: 
<img src="<finalproject/static/imgs/majors.png" alt="Distribution of Majors Graph."  width="800"/>
This relational plot maps the intersection of student departments and their technical backgrounds, revealing clear clusters for targeted grouping. By visualizing the data points (majors) against the experience tiers, we can see that certain large majors, such as Economics and Psychology, have a high density of beginners. This graph serves as the reference for the double-targeted strategy, proving that we can form cohesive groups of students who share both a common academic major and a similar starting point in coding.

Graph 3: 
<img src="<finalproject/static/imgs/grades.png" alt="Distribution of Grades. "  width="800"/>
This categorical plot examines the relationship between a student's seniority (graduation year) and their prior experience. The distribution indicates that the beginner population is spread across all four years, though there is a noticeable peak among underclassmen. This analysis suggests that while experience is the primary factor for grouping, "year" could be used as a secondary filter to group students with their own class cohorts, further increasing the social comfort and likeness of the students in the study groups.

Other:
Beyond technical background and major, the analysis identifies graduation year as a powerful secondary filter. In future iterations, I would refine the grouping logic to consider whether opposite-matching (seniors with seniors) or similar-matching (seniors with first-years) provides better outcomes. Scientific studies suggest that underclassmen often benefit from the organizational habits of upperclassmen, even if both are beginners in coding. This could be a topic to explore in future iterations.

Conclusion: 

The data analysis significantly supports the implementation of targeted study groups based on a combination of experience level and academic major. The initial distribution analysis revealed that the vast majority of the student population consists of absolute beginners, confirming a massive demand for protected, low-intimidation learning environments. Furthermore, by using the custom get_targeted_group helper function, the results demonstrated that large clusters of students exist within specific intersections, such as the many Economics majors and Psychology majors who all reported having "None to less than one month" of prior experience. This proves that it would be very beneficial to form multiple study groups where students share a common technical skill and knowledge set, validating the core logic of the proposal.

However, adopting this idea involves several potential costs and trade-offs. From a logistical standpoint, the administrative overhead required to manage dozens of these small groups is substantial, especially for majors with very low representation, such as the Chemistry cohort. There is also a risk that strictly grouping students by major may inadvertently prevent the interdisciplinary collaboration that often can lead to novel innovation in introductory courses. Additionally, stakeholders in the higher experience tiers appear to be scattered thinly across various majors, making it difficult to provide them with the same level of peer-matching as the beginner or even intermediate cohorts.

To move this idea forward, several refinements and extensions should be explored in future work. A system should be implemented to handle small groups. For example, if a specific major-experience intersection has fewer than a certain amount students (say under 5, for example), the algorithm should automatically merge them into a broader career/major track such as "General Science" or "Social Science". Furthermore, the next phase of data collection must prioritize scheduling availability to ensure these targeted rosters can actually meet. Finally, the model could be refined to monitor the difficulty ratings within these groups, allowing for the strategic allocation of additional help to groups in high-stress majors that report the most struggle, ensuring the final implementation provides both social comfort and academic success.