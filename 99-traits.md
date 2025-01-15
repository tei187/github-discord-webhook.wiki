# Traits

This page describes the traits used in the github-discord-webhook project and explains how they are utilized.

## Available Traits

### UsesMagicGetter

Located in `src\Traits\UsesMagicGetter.php`, this trait provides a magic getter method for accessing properties of an object.

**Usage:**
- Implement this trait in classes where you want to allow access to protected or private properties without explicitly defining getter methods for each property.

**Key Method:**
- `__get($param)`: Retrieves the value of the specified property from the object.

<br>

### PayloadUsesPusher

Located in `src\Traits\PayloadUsesPusher.php`, this trait handles the Pusher object based on the payload of a GitHub webhook request.

**Usage:**
- Use this trait in classes that need to work with information about the user who pushed commits.

**Key Properties and Methods:**
- `$pusher`: An object containing sender information (login, url, email).
- `makePusher(object $decoded)`: Creates a new `\stdClass` object with pusher details.

<br>

### PayloadUsesBranch

Located in `src\Traits\PayloadUsesBranch.php`, this trait provides functionality for working with the Git branch associated with a GitHub webhook request.

**Usage:**
- Implement this trait in classes that need to handle branch-related information from webhook payloads.

**Key Properties and Methods:**
- `$branch`: The name of the Git branch associated with the webhook request.
- `makeBranch(object $decoded)`: Extracts the branch name from the decoded payload data.

<br>

### PayloadUsesRepo

Located in `src\Traits\PayloadUsesRepo.php`, this trait works with GitHub repository information extracted from a webhook payload.

**Usage:**
- Use this trait in classes that need to handle repository-related information from webhook payloads.

**Key Properties and Methods:**
- `$repo`: An object containing repository information (name, fullname, url).
- `makeRepo(object $decoded)`: Creates a new repository object from the provided decoded payload.

<br>

### PayloadUsesSender

Located in `src\Traits\PayloadUsesSender.php`, this trait handles the sender information from a GitHub webhook payload.

**Usage:**
- Implement this trait in classes that need to work with information about the entity who sent the commits.

**Key Properties and Methods:**
- `$sender`: An object containing sender information (login, url, avatar, type).
- `makeSender(object $decoded)`: Creates a new `\stdClass` object with sender details.

<br>

### PayloadUsesFork

Located in `src\Traits\PayloadUsesFork.php`, this trait provides functionality for working with fork information from a GitHub webhook payload.

**Usage:**
- Use this trait in classes that need to handle fork-related (as for 1.2.0 `forkee`) information from webhook payloads.

**Key Properties and Methods:**
- `$forkee`: An object containing fork information (name, url, avatar, type).
- `makeFork(object $decoded)`: Creates a new fork object from the provided decoded payload.