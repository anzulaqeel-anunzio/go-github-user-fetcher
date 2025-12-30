# GitHub User Data Fetcher (Go)

A simple Go library to fetch user data and repositories from the GitHub API.

## Features

-   **User Profile**: Get public user information.
-   **Repositories**: List generic repositories for a user.
-   **No Authentication (optional)**: Works for public data, but rate limits apply.
-   **Dependency Free**: Uses standard `net/http` and `encoding/json`.

## Installation

```bash
go get github.com/anunzio/github-fetcher
```

## Usage

```go
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/anunzio/github-fetcher/github"
)

func main() {
	// Optional: Use token from env for higher rate limits
	token := os.Getenv("GITHUB_TOKEN")
	client := github.NewClient(token)

	// Fetch User
	user, err := client.GetUser("octocat")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("User: %s (Bio: %s)\n", user.Name, user.Bio)

	// Fetch Repos
	repos, err := client.GetRepos("octocat")
	if err != nil {
		log.Fatal(err)
	}

	for _, repo := range repos {
		fmt.Printf("- %s (Stars: %d)\n", repo.Name, repo.StargazersCount)
	}
}
```

## Contact

Developed for Anunzio International by Anzul Aqeel.
Contact +971545822608 or +971585515742.

## License

MIT


---
### 🔗 Part of the "Ultimate Utility Toolkit"
This tool is part of the **[Anunzio International Utility Toolkit](https://github.com/anzulaqeel-anunzio/ultimate-utility-toolkit)**.
Check out the full collection of **180+ developer tools, scripts, and templates** in the master repository.

Developed for Anunzio International by Anzul Aqeel.
