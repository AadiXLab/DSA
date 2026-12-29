<p align="center">
  <img src=".github/assets/crimson-overview.svg" width="100%" alt="DSA — Java data structures and algorithms practice; understand, choose a pattern, implement and analyze."/>
</p>

# Data Structures & Algorithms

A personal Java-based coding practice repository maintained by **[Aditya Jaiswal / AadiXLab](https://github.com/AadiXLab)**. It organizes solutions to algorithmic problems by problem directory and emphasizes choosing the appropriate data structure, recognizing reusable patterns, and analyzing complexity.

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/JAVA-ALGORITHMS-BE123C?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white&amp;labelColor=171017"/>
  <a href="#topic-index"><img alt="Explore topic index" src="https://img.shields.io/badge/EXPLORE-PROBLEMS-9F1239?style=for-the-badge&amp;labelColor=171017"/></a>
  <a href="https://github.com/AadiXLab/DSA/commits/main/"><img alt="View commit history" src="https://img.shields.io/badge/VIEW-ACTIVITY-E11D48?style=for-the-badge&amp;logo=github&amp;logoColor=white&amp;labelColor=171017"/></a>
</p>

## Topic index

Selected examples from the repository, organized by common problem-solving patterns. A problem may use more than one technique; these examples are not a complete problem count or a claim of mastery.

| Pattern | Selected problems |
| :-- | :-- |
| **Arrays & hashing** | [Two Sum](1-two-sum/) · [Group Anagrams](49-group-anagrams/) · [Longest Consecutive Sequence](128-longest-consecutive-sequence/) |
| **Two pointers** | [Valid Palindrome](125-valid-palindrome/) · [3Sum](15-3sum/) |
| **Sliding window** | [Longest Substring Without Repeating Characters](3-longest-substring-without-repeating-characters/) · [Find All Anagrams in a String](438-find-all-anagrams-in-a-string/) |
| **Prefix sum & array products** | [Find Pivot Index](724-find-pivot-index/) · [Subarray Sum Equals K](560-subarray-sum-equals-k/) · [Product of Array Except Self](238-product-of-array-except-self/) |
| **Intervals** | [Merge Intervals](56-merge-intervals/) · [Insert Interval](57-insert-interval/) |
| **Frequency & selection** | [Top K Frequent Elements](347-top-k-frequent-elements/) · [Sort Characters By Frequency](451-sort-characters-by-frequency/) |
| **Graph and grid traversal** | [Number of Islands](200-number-of-islands/) · [Flood Fill](733-flood-fill/) · [Shortest Path in Binary Matrix](1171-shortest-path-in-binary-matrix/) |
| **Dynamic programming & sequences** | [Maximum Product Subarray](152-maximum-product-subarray/) · [Palindromic Substrings](647-palindromic-substrings/) |

## Practice workflow

```mermaid
flowchart LR
    A[Read problem] --> B[Identify constraints]
    B --> C[Select a pattern]
    C --> D[Implement in Java]
    D --> E[Test edge cases]
    E --> F[Analyze complexity]
```

For each new problem, the goal is to consider:

- **Correctness:** common cases, empty or boundary inputs, duplicates and overflow where relevant.
- **Efficiency:** time and auxiliary-space complexity.
- **Clarity:** straightforward algorithm structure and maintainable Java code.
- **Learning:** compare brute-force and optimized approaches where appropriate.

## Browse locally

```bash
git clone https://github.com/AadiXLab/DSA.git
cd DSA
```

Open the relevant problem directory. Many submissions use an online-judge method signature rather than a standalone `main` program; provide a test harness or use the original judge environment when running such solutions locally. The repository is not presented as a single executable application.

## Links

- [Repository files](https://github.com/AadiXLab/DSA)
- [Commit history](https://github.com/AadiXLab/DSA/commits/main/)
- [AadiXLab developer portfolio](https://github.com/AadiXLab)

<p align="center"><code>&lt; THINK. IMPLEMENT. VERIFY. REPEAT. /&gt;</code></p>
