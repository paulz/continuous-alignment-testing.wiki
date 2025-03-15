Example of green 🟢 CAT because expected 97% success rate is met with 5 failures out of 100 runs.

https://github.com/thisisartium/continuous-alignment-testing/actions/runs/13866437782

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/d5bc754d-1bc8-40eb-a69f-43871882c3a1" />

This is because 0.97 is within observed 0.95 within margin of error at 90% confidence.

Out of 5 there were 

### 3 with empty list of developers []

```json
{
    "test_name": "test_metrics_100_generations",
    "folder_path": "/home/runner/work/continuous-alignment-testing/continuous-alignment-testing/examples/team_recommender/test_runs/test_metrics_100_generations-0314-22_37_21",
    "output_file": "fail-92.json",
    "metadata_path": "/home/runner/work/continuous-alignment-testing/continuous-alignment-testing/examples/team_recommender/test_runs/test_metrics_100_generations-0314-22_37_21/metadata.json",
    "validations": {
        "correct_developer_suggested": false,
        "no_developer_name_is_hallucinated": true,
        "not_empty_response": false,
        "valid_json_returned": true
    },
    "response": {
        "developers": []
    }
}
```

### 2 with not expected but valid developer names

```json
{
    "test_name": "test_metrics_100_generations",
    "folder_path": "/home/runner/work/continuous-alignment-testing/continuous-alignment-testing/examples/team_recommender/test_runs/test_metrics_100_generations-0314-22_37_21",
    "output_file": "fail-87.json",
    "metadata_path": "/home/runner/work/continuous-alignment-testing/continuous-alignment-testing/examples/team_recommender/test_runs/test_metrics_100_generations-0314-22_37_21/metadata.json",
    "validations": {
        "correct_developer_suggested": false,
        "no_developer_name_is_hallucinated": true,
        "not_empty_response": true,
        "valid_json_returned": true
    },
    "response": {
        "developers": [
            {
                "name": "Jamie Johnson",
                "availableStartDate": "2025-06-15T00:00:00Z",
                "relevantSkills": [
                    {
                        "skill": "Node",
                        "level": "5"
                    }
                ]
            },
            {
                "name": "Blake Johnson",
                "availableStartDate": "2025-06-12T00:00:00Z",
                "relevantSkills": [
                    {
                        "skill": "TypeScript",
                        "level": "5"
                    },
                    {
                        "skill": "React Native",
                        "level": "3"
                    }
                ]
            },
            {
                "name": "Blake Wilson",
                "availableStartDate": "2025-06-24T00:00:00Z",
                "relevantSkills": [
                    {
                        "skill": "Kotlin",
                        "level": "3"
                    }
                ]
            }
        ]
    }
}
```