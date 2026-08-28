# {{project_name}}

**[INSTRUCTION]** Repository-root README of the project repository. Generate in English. Technical and concise: what it is, how to run it, how it is laid out. Business and governance detail belongs in the wiki, not here.

**[INSTRUCTION]** One or two sentences: what the project does and what it produces.
**[FALLBACK]** [Information not derivable from the provided files — requires input from the maintainer]

## Requirements

**[INSTRUCTION]** Runtime version and dependencies, taken from the actual manifest (requirements.txt, pyproject.toml, package.json, pom.xml). Never invent a virtualenv or Conda activation line: emit one only if the workspace documents it.
**[FALLBACK]** [No dependency manifest found in the provided files]

## Installation

**[FORMAT]** A fenced shell block with the real install commands found in the repository.
**[FALLBACK]** [Information not derivable from the provided files — requires input from the maintainer]

## Usage

**[INSTRUCTION]** Real entry points and commands present in the repository, with the arguments they actually accept.
**[FALLBACK]** [Information not derivable from the provided files — requires input from the maintainer]

## Configuration

**[INSTRUCTION]** Environment variables and configuration keys by name and purpose only. Never reproduce a secret value.
**[FORMAT]** Table: Variable | Purpose | Required
**[FALLBACK]** [No configuration files found in the provided files]

## Project structure

**[FORMAT]** A fenced block listing the significant directories, one line of purpose each.

## Interface

{{ui_info}}

## Changelog

{{changelog}}

## License

**[INSTRUCTION]** Read from the LICENSE file if present.
**[FALLBACK]** [No licence file found in the provided files]
