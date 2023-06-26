# LeMUR

[AssemblyAI's LeMUR](https://www.assemblyai.com/blog/lemur-early-access/) is a free-to-use framework for applying powerful LLMs to transcribed speech.

We can leverage LeMUR to apply generative AI prompts on transcribed audio and YouTube links.

## LeMUR Usage

To get started, head over to the [LeMUR playground](https://www.assemblyai.com/playground/v2/) with either a YouTube link or an audio file. AssemblyAI will transcribe the audio file, then feed it into [Anthropic's Claude](https://www.anthropic.com/index/introducing-claude) to leverage up to 150,000 tokens in its context window. Due to this, your video or audio file can be up to 10 hours long as of June 2023.

LeMUR has three basic features: Question & Answer, Custom Summary, and AI Coaching. We'll go over how to use these in the next session.

## Usage Guidelines

To use PromptX LeMUR prompts, copy and paste the respective prompts into the corresponding input field of the LeMUR playground.

## Submission Guidelines

Because LeMUR has different input formats for its different features, you'll need to specify which feature you're using at the top of the prompt.

### Examples

#### Question & Answer
`> Title`

`LeMUR Feature: Q&A`

`Question: ask something about the transcript`

`Context (optional):`

`Answer format (optional):`

#### Custom Summary

`> Title`

`LeMUR Feature: Custom Summary`

`Context (optional): Describe the context of the transcription`

`Type of summary (optional): How would you like the summary structured?`

#### AI Coaching

`> Title`

`LeMUR Feature: AI Coach`

`What would you like to be coached on?: How could I improve this transcript for more engagement?`



