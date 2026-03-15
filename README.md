# Ollama Web Summarizer

A Python project that scrapes webpage content and generates concise summaries locally using **BeautifulSoup** and **Ollama** with **Llama 3.2**.

## Overview

This project takes a webpage URL, extracts the useful text content, removes irrelevant elements like scripts and images, and sends the cleaned content to a locally running large language model through Ollama for summarization.

This is useful for:
- summarizing articles and webpages quickly
- avoiding paid API usage
- running AI models locally for better privacy
- learning how web scraping and local LLM inference work together

## Features

- Scrapes webpage content using `requests` and `BeautifulSoup`
- Removes non-essential HTML elements
- Uses a local Ollama model instead of a cloud API
- Generates short summaries in Markdown format
- Simple and easy-to-understand Python structure

## Technologies Used

- Python
- Requests
- BeautifulSoup4
- Ollama
- Llama 3.2
- IPython Display

## How It Works

1. A URL is passed into the program
2. The webpage is downloaded and parsed
3. Unnecessary tags such as `script`, `style`, `img`, and `input` are removed
4. The visible text content is extracted
5. The cleaned text is sent to the Ollama model
6. A short Markdown summary is returned and displayed

## Installation

Make sure you have Python installed, then install the required packages:

```bash
pip install requests beautifulsoup4 ollama ipython

## Usage

Run the script and call:

```python
display_summary("https://example.com")
