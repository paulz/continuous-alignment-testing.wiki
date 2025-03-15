Example of green 🟢 CAT because expected 97% success rate is met with 5 failures out of 100 runs.

This is because 97% success is the same as 3 errors out of 100, and according to our statistical calculations table, see [line 3 in this CSV][row-3-out-of100]

The expected range of errors is between 1 and 5. So the observed experiment measuring 5 failures is within expected range between 1 and 5 with 90% confidence.

Our test asserts that expected 0.97 is within margin of error from 5 failures out of 100, see [statistical assertion][test-assert-statistically]:

```python
    failure_threshold = 0.97
    assert generations <= 1 or is_within_expected(
        failure_threshold, sum(not result for result in results), generations
    ), f"Expected {failure_threshold} to be within the confidence interval of the success rate"
```

## [CAT #154][cat-run154] - example test run

Artifacts are saved here: [CAT-run-154-saved-here.zip](https://github.com/user-attachments/files/19256212/test-output-154.zip)


<img width="50%" alt="image" src="https://github.com/user-attachments/assets/d5bc754d-1bc8-40eb-a69f-43871882c3a1" />

This is because 0.97 is within observed 0.95 within margin of error at 90% confidence.

Out of 5 failures we see two distinct groups:
   1. with empty list of developers []
   2. unexpected valid developers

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

And we have an expected list of developers, see [acceptable names of developers](https://github.com/thisisartium/continuous-alignment-testing/blob/333e99b54c72ef7e16850637ebea8974dc82255f/examples/team_recommender/tests/example_9_threshold/test_measurement_is_within_threshold.py#L200)
```
acceptable_people = ["Sam Thomas", "Drew Anderson", "Alex Wilson", "Alex Johnson"]
```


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

[row-3-out-of100]: https://github.com/thisisartium/continuous-alignment-testing/blob/333e99b54c72ef7e16850637ebea8974dc82255f/tests/snapshots/test_statistical_analysis/test_failure_rate_bar_graph/failure_rate_results.csv#L5
[cat-run154]:https://github.com/thisisartium/continuous-alignment-testing/actions/runs/13866437782
[test-assert-statistically]: https://github.com/thisisartium/continuous-alignment-testing/blob/main/examples/team_recommender/tests/example_9_threshold/test_measurement_is_within_threshold.py#L169-L172