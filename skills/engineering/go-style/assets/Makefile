# Go quality gates. make ci runs exactly what CI runs.
# From the go-style skill. Change tool versions here and nowhere else.

GOLANGCI_LINT_VERSION := v2.15.0
GOVULNCHECK_VERSION   := v1.10.0

BIN           := $(CURDIR)/.bin
GOLANGCI_LINT := $(BIN)/golangci-lint-$(GOLANGCI_LINT_VERSION)

SHELL         := bash
.SHELLFLAGS   := -eu -o pipefail -c
.DEFAULT_GOAL := help
.PHONY: help fmt fmt-check lint test cover vuln tidy-check fix-check ci tools clean

help: ## List the targets
	@awk 'BEGIN {FS = ":.*## "} /^[a-z-]+:.*## / {printf "  %-12s %s\n", $$1, $$2}' $(MAKEFILE_LIST)

fmt: tools ## Format the code in place (gofmt -s, goimports, rewrite rules)
	$(GOLANGCI_LINT) fmt

fmt-check: tools ## Fail if a file is not formatted
	$(GOLANGCI_LINT) fmt --diff

lint: tools ## Run golangci-lint with .golangci.yml
	$(GOLANGCI_LINT) run

test: ## Run the tests with the race detector, in random order
	go test -race -shuffle=on ./...

cover: ## Write coverage.out and print the total
	go test -race -coverprofile=coverage.out ./...
	go tool cover -func=coverage.out | tail -n 1

vuln: ## Report known vulnerabilities that the code can reach
	go run golang.org/x/vuln/cmd/govulncheck@$(GOVULNCHECK_VERSION) ./...

tidy-check: ## Fail if go.mod or go.sum needs go mod tidy
	go mod tidy -diff

fix-check: ## Fail if go fix would modernize the code
	go fix -diff ./...

ci: fmt-check tidy-check fix-check lint test vuln ## Run every gate, cheapest first

tools: $(GOLANGCI_LINT) ## Download the pinned tools into .bin/

$(GOLANGCI_LINT):
	mkdir -p $(BIN)
	curl -sSfL https://raw.githubusercontent.com/golangci/golangci-lint/$(GOLANGCI_LINT_VERSION)/install.sh | sh -s -- -b $(BIN) $(GOLANGCI_LINT_VERSION)
	mv $(BIN)/golangci-lint $@

clean: ## Remove downloaded tools and coverage output
	rm -rf $(BIN) coverage.out
