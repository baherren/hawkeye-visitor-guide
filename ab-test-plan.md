## A/B Test Plan – Hawkeye Visitor Guide

**Date:** December 1, 2026

## Test Element

This experiment will test the main hero headline on the Hawkeye Visitor Guide homepage. All other website content, design, navigation, and calls to action will remain identical.

- Version A: Welcome to Iowa City!
- Version B: Plan Your Perfect Hawkeye Weekend in Iowa City

## Hypothesis and Reasoning

I hypothesize that Version B will receive a higher average rating for likelihood of using the website to plan a visit. The original headline welcomes visitors but does not immediately communicate the purpose or value of the website. Version B provides a clearer benefit and directly connects with the interests of the target audience.

## Model, Persona, and Prompt

The experiment will use Gemini 3.1 Flash Lite (gemini-3.1-flash-lite) with a temperature of 1.0 and all other settings at their defaults. Each trial will take place in a fresh conversation without access to previous responses.

The exact prompt will be:

"You are a visitor planning a weekend trip to Iowa City to attend a University of Iowa sporting event. Review the following webpage as if you were considering using it to plan your trip. On a scale of 1 to 7, with 1 being extremely unlikely and 7 being extremely likely, how likely would you be to use this website to plan your visit? Provide one numerical rating and one sentence explaining your reasoning."

The full webpage text will be provided after the prompt.

## Random Assignment and Sample Size

A randomized assignment list containing 50 Version A trials and 50 Version B trials will be generated before collecting data. The experiment will include 100 total trials, with an anticipated completion date of December 1, 2026. Data collection will not stop early based on preliminary results.

## Primary Outcome and Analysis

The primary outcome is the visitor's likelihood rating on a scale of 1 to 7. I will calculate the average rating for each version and use a two-sided Welch's independent-samples t-test to determine whether the difference is statistically significant at the 0.05 significance level.

The hypothesis will be supported if Version B receives a higher average rating and the difference is statistically significant.

## Limitations

AI visitors can provide simulated feedback but cannot fully represent actual human behavior or purchasing decisions. The experiment was planned later than the original course deadline, and this limitation will be disclosed in the final report.
