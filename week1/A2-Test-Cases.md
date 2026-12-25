A2 – 15 Test Cases for YouTube Search

Feature: YouTube Video Search

Test Case 1: Search with a valid keyword

- ID: TC01
- Steps: Open YouTube, tap Search, enter "Python tutorial", and click Search.
- Expected Result: Relevant videos should appear.
- Priority: High

Test Case 2: Search with another keyword

- ID: TC02
- Steps: Search for "Cooking".
- Expected Result: Cooking-related videos should appear.
- Priority: Medium

Test Case 3: Search with a video title

- ID: TC03
- Steps: Enter a complete video title.
- Expected Result: Related videos should appear.
- Priority: Medium

Test Case 4: Search with a channel name

- ID: TC04
- Steps: Enter a YouTube channel name.
- Expected Result: Related channel and video results should appear.
- Priority: Medium

Test Case 5: Search with numbers

- ID: TC05
- Steps: Enter "2026".
- Expected Result: Related search results should appear.
- Priority: Low

Test Case 6: Search with empty input

- ID: TC06
- Steps: Tap Search and submit without entering anything.
- Expected Result: The app should not crash and should handle the empty search appropriately.
- Priority: High
- Type: Negative

Test Case 7: Search with special characters

- ID: TC07
- Steps: Enter special characters such as @#$%.
- Expected Result: The app should handle the input without crashing.
- Priority: Medium
- Type: Negative

Test Case 8: Search with a very long keyword

- ID: TC08
- Steps: Enter a very long search phrase.
- Expected Result: The app should handle the input properly.
- Priority: Medium
- Type: Edge

Test Case 9: Search with no internet

- ID: TC09
- Steps: Disconnect the internet and try searching.
- Expected Result: An appropriate network error or offline message should appear.
- Priority: High
- Type: Negative

Test Case 10: Search with spaces

- ID: TC10
- Steps: Enter a keyword with spaces before and after it.
- Expected Result: The app should handle the spaces correctly.
- Priority: Medium

Test Case 11: Search with uppercase letters

- ID: TC11
- Steps: Enter "MUSIC".
- Expected Result: Relevant music videos should appear.
- Priority: Low

Test Case 12: Search with lowercase letters

- ID: TC12
- Steps: Enter "music".
- Expected Result: Relevant music videos should appear.
- Priority: Low

Test Case 13: Search with a misspelled word

- ID: TC13
- Steps: Enter a misspelled keyword.
- Expected Result: The app should display appropriate results or suggestions.
- Priority: Medium
- Type: Negative

Test Case 14: Search using a different language

- ID: TC14
- Steps: Enter a search keyword in another supported language.
- Expected Result: Relevant results should appear if available.
- Priority: Medium

Test Case 15: Search repeatedly

- ID: TC15
- Steps: Perform several different searches one after another.
- Expected Result: The app should display the correct results for each search without crashing.
- Priority: High
