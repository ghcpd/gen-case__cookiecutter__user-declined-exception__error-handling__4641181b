# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_generate_context.py::test_apply_overwrites_does_not_modify_choices_for_invalid_overwrite tests/test_prompt.py::test_prompt_should_ask_and_exit_on_user_no_answer -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
