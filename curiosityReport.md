# Curiosity Report: Automated Audio Plugin Testing with pluginval

## Why I Was Curious
I have always been interested in audio and music production, and more recently I have been interested in combining that with software development. Audio plugins are pieces of software that run inside a digital audio workstation (DAW) and allow users to manipulate or generate audio. Some common examples include equalizers, compressors, reverbs, and synthesizers.

In my free time, I have been learning how to develop my own audio plugins using C++ and the JUCE framework. I have been working on a parametric equalizer plugin called Charlie-Q. Most of my focus has been learning how to process audio and build a functional user interface, but I haven't spent much time learning how to properly test it.

![My Charlie-Q audio plugin](curiosity-report/CharlieQ.png)

Throughout this course, we have learned a lot about automated testing and continuous integration, primarily in the context of web applications. This made me curious about how professional audio software developers automate their testing and ensure that their plugins are stable and compatible with different hosts. I wanted to explore existing tools for audio plugin validation and see what I could learn by testing my own plugin.

## What Is pluginval?
Pluginval is a free and open-source audio plugin validation tool developed by Tracktion. It supports VST, VST3, and AU plugins on macOS, Windows, and Linux. Its main purpose is to test the stability and compatibility of audio plugins with their hosts.

Audio plugins have to work under a variety of conditions, including different sample rates, buffer sizes, channel configurations, and parameter changes. Manually testing all of these combinations would be tedious, especially when releasing frequent updates to a plugin.

Pluginval provides ten different strictness levels. Lower levels perform basic compatibility tests, while higher levels perform more extensive tests such as parameter fuzzing, state restoration, and thread safety testing. Level 5 is the recommended minimum for compatibility.

One feature that I found particularly useful was the ability to run pluginval entirely from the command line. This makes it possible to automate plugin validation without having to manually open up a plugin in a DAW.

## Current State of the Art
Pluginval is not the only tool available for audio plugin validation. Apple provides its own validation tool called auval for Audio Units, and Steinberg provides a VST3 validator as a part of its VST3 SDK. Both are designed to check whether plugins conform to their respective plugin standards.

One advantage of pluginval is that it supports multiple plugin formats and operating systems through a single testing tool. It can also integrate these format-specific validators into its testing process.

These tools can be incorperated into continuous integration pipelines so that plugins are automatically validated whenever new code is built. This allows developers to detect compatibility and stability issues before distributing updates to users. However, automated validation should still be used alongside manual listening tests and testing in actual DAWs.

## Connection to CS 329
Throughout this course, we have learned about the importance of automated testing and integrating tests into a CI/CD pipeline. Pluginval makes it possible to apply these same principles to audio software development. 

When pluginval finishes validating a plugin, it returns an exit code indicating whether validation was successful. This makes it possible to include pluginval as a step in a GitHub Actions workflow that automatically tests a newly built plugin and prevents deployment if validation fails.

Pluginval also allows developers to adjust the strictness of their testing. For example, a developer could run quicker tests on every commit and more extensive tests before publishing a new release. I could see myself running the quicker tests while developing my plugin and then running the more thorough tests before actually releasing it.

## My Experiment

### Experimental Setup
For my experiment, I wanted to understand how the different strictness levels affect the amount of testing performed, the execution time, and the ability to discover potential problems with a plugin.

I chose to test two audio plugins that I already had installed on my Macbook:
- **Charlie-Q:** My own unfinished parametric equalizer plugin developed using C++ and JUCE, installed as an Audio Unit (AU).
- **OTT:** A popular third-party multiband compressor plugin installed as a VST3.

I tested each plugin at strictness levels 1, 5, and 10, representing basic, recommended, and maximum validation strictness. I used a fixed random seed of 42 to make the experiments more reproducible.

For each test, I recorded the exit code, execution time, number of test groups started, number of assertion messages, and number of warnings.

I conducted these experiments using pluginval v1.0.4 on an Intel-based MacBook Pro. Since the plugins were installed in different formats and each configuration was tested once, the results are intended to demonstrated pluginval's capabilities rather than directly compare the overall quality of the two plugins.

### Reproduction Steps (MacOS)
1. Download pluginval from its [GitHub releases page](https://github.com/Tracktion/pluginval/releases).
2. Extract the macOS release and move `pluginval.app` into the Applications folder.
3. Verify the installation by running:

```bash
/Applications/pluginval.app/Contents/MacOS/pluginval -h
```

4. Locate the installed audio plugins. On macOS, Audio Units are typically located in `Library/Audio/Plug-Ins/Components`, while VST3 plugins are located in `Library/Audio/Plug-Ins/VST3`, either under the user's home directory or at the system level.

5. Run the following Bash script to automate the six validation experiments. The plugin paths can be modified to test other installed plugins.

```bash
#!/bin/bash

VALIDATOR="/Applications/pluginval.app/Contents/MacOS/pluginval"
CHARLIE="$HOME/Library/Audio/Plug-Ins/Components/Charlie-Q.component"
OTT="/Library/Audio/Plug-Ins/VST3/OTT.vst3"

RESULTS="$HOME/pluginval-experiment"
mkdir -p "$RESULTS"

echo "Plugin,Level,ExitCode,Seconds,TestGroups,Assertions,Warnings" \
    > "$RESULTS/summary.csv"

for name in CharlieQ OTT; do
    if [ "$name" = "CharlieQ" ]; then
        plugin="$CHARLIE"
    else
        plugin="$OTT"
    fi

    for level in 1 5 10; do
        echo "Testing $name at level $level..."

        log="$RESULTS/$name-level-$level.txt"
        start=$SECONDS

        "$VALIDATOR" \
            --strictness-level "$level" \
            --random-seed 42 \
            "$plugin" > "$log" 2>&1

        status=$?
        duration=$((SECONDS - start))

        tests=$(grep -c "Starting tests in:" "$log")
        assertions=$(grep -c "Assertion failure" "$log")
        warnings=$(grep -c "WARNING:" "$log")

        echo "$name,$level,$status,$duration,$tests,$assertions,$warnings" \
            >> "$RESULTS/summary.csv"

        echo "Finished: exit=$status, time=${duration}s"
    done
done

column -s, -t "$RESULTS/summary.csv"
```

This script runs pluginval at each strictness level, saves the complete output of each test to a log file, and generates a CSV file summarizing the results. This allowed me to conduct all six experiments automatically without having to manually interact with either plugin.

### Results
The following table shows the results of the six automated validation runs.

| Plugin | Strictness Level | Exit Code | Duration (s) | Test Groups Started | Assertions | Warnings |
|--------|------------------|-----------|--------------|---------------------|------------|----------|
| CharlieQ | 1 | 0 | 1 | 4 | 1 | 0 |
| CharlieQ | 5 | 0 | 4 | 19 | 88 | 1 |
| CharlieQ | 10 | 0 | 16 | 25 | 669 | 1 |
| OTT | 1 | 0 | 2 | 4 | 0 | 0 |
| OTT | 5 | 9 | 4 | 12 | 0 | 0 |
| OTT | 10 | 9 | 14 | 14 | 0 | 0 |

An exit code of 0 indicates successful validation, while a nonzero exit code indicates that validation was unsuccessful.

The complete validation logs and CSV summary are available
[in this directory](curiosity-report/results).

### Observations
The first thing I noticed was how much the number of tests and execution time increased with the strictness level. For Charlie-Q, the number of test groups increased from 4 to 25, and the execution time increased from 1 to 16 seconds. 

At higher strictness levels, pluginval performed additional tests involving parameter fuzzing, thread safety, and plugin state restoration. It also tested audio processing across 15 different combinations of sample rates and buffer sizes.

One thing that surprised me was that CharlieQ passed all three strictness levels despite producing 669 JUCE assertion messages at level 10. After looking through the logs, I found that these assertions came from four different source locations:

| Assertion Location | Occurrences |
|--------------------|-------------|
| juce_String.cpp:327 | 656 |
| juce_NormalisableRange.h:256 | 8 |
| juce_NormalisableRange.h:213 | 4 |
| juce_AudioProcessor.cpp:451 | 1 |

These are repeated assertion messages rather than 669 separate bugs. This gives me some areas of my own plugin to investigate further.

I was also surprised that OTT did not successfully complete validation at levels 5 and 10. Both runs ended during the Automatable Parameters test with the following message:

```text
pluginval received Segmentation fault: 11, exiting immediately
```

Without further investigation, I cannot determine whether the crash was caused by OTT, pluginval, or an interaction between the two. However, it demonstrates how automated validation can uncover potential compatibility issues.

## What I Learned
Before doing this experiment, I had mostly thought about testing audio plugins by opening them in a DAW, adjusting their parameters, and listening to the audio output. I now have a better understanding of how much of the testing process can be automated.

One of my biggest takeaways was that passing an automated test suite does not necessarily mean that software is free of problems. My own plugin passed every strictness level, but I know that the plugin is still early in development and very messy. Also, looking through the logs revealed several potential issues that I would not have otherwise known about.

I also learned how easy it would be to incorporate pluginval into a CI/CD pipeline because of its command-line interface and exit codes. In the future, I would like to incorporate automated validation into my own audio plugin projects rather than relying entirely on manual testing.

## References
1. [Tracktion - pluginval Documentation](https://github.com/Tracktion/pluginval)
2. [Tracktion - Adding pluginval to CI](https://github.com/Tracktion/pluginval/blob/develop/docs/Adding%20pluginval%20to%20CI.md)
3. [Apple - Audio Unit Development Fundamentals](https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioUnitProgrammingGuide/AudioUnitDevelopmentFundamentals/AudioUnitDevelopmentFundamentals.html)
4. [Steinberg - VST3 SDK](https://github.com/steinbergmedia/vst3sdk)