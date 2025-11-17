# CLAUDE.md - AI Assistant Guide for POPPER

**Last Updated:** 2025-11-17
**Version:** 1.0.0
**Repository:** POPPER - Automated Hypothesis Validation Framework

This document provides comprehensive guidance for AI assistants (like Claude, GPT-4, etc.) working with the POPPER codebase. It explains the architecture, conventions, workflows, and best practices to follow when contributing to or helping developers with this project.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Architectural Concepts](#key-architectural-concepts)
4. [Development Workflows](#development-workflows)
5. [Coding Conventions](#coding-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [Important Gotchas](#important-gotchas)
10. [Resources](#resources)

---

## Project Overview

### What is POPPER?

POPPER is an **agentic framework for automated hypothesis validation** using sequential falsification testing, inspired by Karl Popper's philosophy of science. It uses LLM agents to design and execute experiments that attempt to falsify hypotheses, with strict statistical control.

**Key Capabilities:**
- Automated experimental design for hypothesis testing
- Sequential falsification with Type-I error control
- Multi-domain support (biology, economics, sociology)
- Multiple LLM backends (OpenAI, Anthropic, local models)
- Statistical rigor (E-value, Fisher's method, likelihood ratios)

### Research Context

- **Paper:** "Automated Hypothesis Validation with Agentic Sequential Falsifications"
- **arXiv:** 2502.09858
- **Performance:** Comparable to human scientists, 10x faster
- **Current Version:** 0.0.5 (PyPI: `popper_agent`)

### Tech Stack

```python
# Core Dependencies
langchain==0.3.7          # LLM orchestration
langgraph==0.2.39         # Graph-based workflows
langchain_openai==0.2.11  # OpenAI integration
langchain_anthropic==0.2.3 # Anthropic integration
pydantic==2.9.2           # Data validation
scipy==1.13.1             # Statistical methods
numpy==1.26.4             # Numerical computing
pandas                    # Data manipulation
gradio                    # Web UI
```

**Python Version:** 3.9+ (tested on 3.9, 3.10)

---

## Codebase Structure

### Directory Layout

```
POPPER/
├── popper/                          # Main package (3,251 lines)
│   ├── __init__.py                  # Package initialization
│   ├── version.py                   # Version string (0.0.5)
│   ├── popper.py                    # High-level API wrapper
│   ├── agent.py                     # Core agent system (1,052 lines)
│   ├── react_agent.py               # ReAct agent implementation
│   ├── react_utils.py               # ReAct utilities
│   ├── utils.py                     # Data loaders and utilities
│   ├── benchmark.py                 # Benchmark dataset loaders
│   ├── prompt_utils.py              # LLM prompts
│   └── llm/                         # LLM integration
│       ├── custom_model.py          # Custom LLM wrapper
│       ├── utils.py                 # JSON parsing
│       └── prompt_utils.py          # Tool binding
│
├── baseline_agents/                 # Baseline comparison agents (1,350 lines)
│   ├── coder_agent.py               # Direct coding baseline
│   ├── coder_utils.py               # Coder utilities
│   ├── react_agent.py               # ReAct baseline
│   ├── react_utils.py               # ReAct utilities
│   ├── self_refine_agent.py         # Self-refinement baseline
│   └── utils/
│       └── dv_log.py                # Logging
│
├── benchmark_scripts/               # Evaluation scripts
│   ├── run_targetval_benchmark.py   # Gene regulation benchmark
│   ├── run_discovery_bench.py       # Multi-domain benchmark
│   ├── run_targetval_baseline.py    # Baseline comparisons
│   └── run_discovery_bench_baseline.py
│
├── figs/                            # Documentation images
├── demo.ipynb                       # Interactive demo notebook
├── README.md                        # User documentation
├── UPDATES.md                       # Status report (NEW)
├── CLAUDE.md                        # This file (NEW)
├── requirements.txt                 # Python dependencies
├── setup.py                         # PyPI package config
├── Dockerfile                       # Container definition
└── .gitignore                       # Git exclusions
```

### File Sizes and Complexity

| File | Lines | Purpose | Complexity |
|------|-------|---------|------------|
| `popper/agent.py` | 1,052 | Core orchestration | **High** |
| `popper/utils.py` | 359 | Data management | Medium |
| `popper/popper.py` | 288 | API wrapper | Low |
| `popper/prompt_utils.py` | 261 | Prompts | Medium |
| `popper/react_agent.py` | 198 | ReAct executor | Medium |
| `popper/llm/custom_model.py` | 452 | LLM adapter | High |

---

## Key Architectural Concepts

### 1. Multi-Agent Architecture

POPPER uses a **graph-based multi-agent system** orchestrated by LangGraph:

```
┌─────────────────────────────────────────────────────────────┐
│                  Sequential Falsification                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │   Proposal   │───>│   Executor   │───>│  Statistical │  │
│  │    Agent     │    │    Agent     │    │  Aggregator  │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│         │                    │                     │         │
│         │ Designs tests      │ Runs code          │ Combines│
│         │                    │ Gets p-values      │ results │
│         v                    v                     v         │
│    Test specs          Code + output         Final decision  │
└─────────────────────────────────────────────────────────────┘
```

**Agent Workflow:**
1. **Proposal Agent** (`falsification_test_proposal_agent`): Designs falsification experiments
2. **Executor Agent** (`falsification_test_coding_agent` OR `falsification_test_react_agent`): Executes tests
3. **Statistical Aggregator**: Combines p-values using E-value, Fisher's, or likelihood ratios
4. **Summarizer**: Synthesizes results into human-readable report

### 2. State Management (GraphState)

Located in `popper/agent.py:52-70`:

```python
class GraphState(TypedDict):
    error: str              # Error flag for control flow
    messages: List          # Conversation history
    generation: str         # Generated code
    iterations: int         # Retry counter
    status: str            # Execution status
    captured_output: str   # stdout/stderr
    p_val: float          # Computed p-value
```

This state flows through the LangGraph workflow, accumulating information at each step.

### 3. Code Execution Model

**Safety First:** Code execution uses multiprocessing for isolation.

```python
# In agent.py - code executes in subprocess with timeout
import multiprocessing
import signal

# Default timeout: 2 minutes (configurable)
signal.alarm(time_limit * 60)
```

**Execution Flow:**
1. LLM generates Python code
2. Code validated for data fabrication
3. Executed in isolated subprocess
4. stdout/stderr captured
5. P-value extracted from output
6. Sanity checks (no 0, no NaN)

### 4. Statistical Methods

Three aggregation methods for combining p-values:

1. **E-value method** (default, recommended):
   ```python
   # Sequential test statistics using E-values
   # Provides anytime-valid inference
   ```

2. **Fisher's method**:
   ```python
   # Combines p-values: -2 * sum(log(p_i))
   # Chi-squared distribution under null
   ```

3. **Likelihood ratio**:
   ```python
   # Uses LLM to estimate P(data|H1) and P(data|H0)
   # Computes Bayes factor
   ```

### 5. LLM Integration Patterns

**Three tiers of LLM support:**

```python
# Tier 1: OpenAI models (native support)
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(model="gpt-4o")

# Tier 2: Anthropic models (native support)
from langchain_anthropic import ChatAnthropic
llm = ChatAnthropic(model="claude-3-5-sonnet-20240620")

# Tier 3: Local models (custom wrapper)
from popper.llm.custom_model import CustomChatOpenAI
llm = CustomChatOpenAI(
    model="mistralai/Mistral-Large-Instruct-2411",
    base_url="http://localhost:40000/v1",
    api_key="custom-key"
)
```

**Custom LLM Wrapper:** `popper/llm/custom_model.py` extends `ChatOpenAI` to add:
- Tool calling for non-OpenAI models
- Message format conversion
- JSON parsing and repair

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone https://github.com/snap-stanford/POPPER.git
cd POPPER

# 2. Create virtual environment
conda create -n popper_dev python=3.10
conda activate popper_dev

# 3. Install dependencies
pip install -r requirements.txt

# 4. Install in development mode
pip install -e .

# 5. Set up API keys
export OPENAI_API_KEY="your-key"
export ANTHROPIC_API_KEY="your-key"

# 6. (Optional) Install development tools
pip install pytest pytest-cov black isort flake8 mypy
```

### Running the Code

**Basic usage:**
```python
from popper import Popper

# Initialize
agent = Popper(llm="claude-3-5-sonnet-20240620")

# Load data
agent.register_data(data_path='./data', loader_type='bio')

# Configure
agent.configure(alpha=0.1, max_num_of_tests=5)

# Validate
results = agent.validate(hypothesis="Gene VAV1 regulates IL-2 production")
```

**With local LLM:**
```python
agent = Popper(
    llm="mistralai/Mistral-Large-Instruct-2411",
    is_locally_served=True,
    server_port=40000
)
```

**Launch UI:**
```python
agent.launch_UI()  # Opens Gradio interface
```

### Running Benchmarks

```bash
# TargetVal (gene regulation)
cd benchmark_scripts
bash run_targetval.sh

# DiscoveryBench (multi-domain)
bash run_discoverybench.sh

# With Docker (recommended for security)
bash run_discoverybench_docker.sh
```

### Making Changes

**When modifying core logic:**

1. **Understand the flow:**
   - Read `popper/agent.py` to understand state transitions
   - Check prompts in `popper/prompt_utils.py`
   - Review data loaders in `popper/utils.py`

2. **Test locally:**
   ```python
   # Create a simple test case
   from popper import Popper
   agent = Popper(llm="claude-3-5-haiku-20241022")  # Cheaper for testing
   agent.register_data(data_path='./data', loader_type='bio')
   agent.configure(alpha=0.1, max_num_of_tests=2)  # Limit tests

   result = agent.validate(hypothesis="Simple test hypothesis")
   print(result)
   ```

3. **Check for regressions:**
   - Run on known examples from `demo.ipynb`
   - Verify statistical properties (Type-I error control)

4. **Update documentation:**
   - Docstrings for new functions
   - README if API changes
   - UPDATES.md for significant features

### Git Workflow

```bash
# 1. Create feature branch
git checkout -b feature/your-feature-name

# 2. Make changes and commit
git add .
git commit -m "feat: description of changes"

# 3. Push to branch
git push -u origin feature/your-feature-name

# 4. Create PR on GitHub
```

**Commit message format:**
```
feat: add new statistical aggregation method
fix: resolve p-value parsing error
docs: update README with local LLM examples
refactor: simplify data loader interface
test: add unit tests for utils.py
```

---

## Coding Conventions

### Python Style

**Follow PEP 8** with these specifics:

```python
# 1. Type hints everywhere
def load_data(path: str, loader_type: Literal['bio', 'custom']) -> Dict[str, Any]:
    """Load dataset from path.

    Args:
        path: Absolute path to data directory
        loader_type: Type of data loader to use

    Returns:
        Dictionary with loaded data
    """
    pass

# 2. Pydantic models for structured data
from pydantic import BaseModel, Field

class TestSpecification(BaseModel):
    """Test specification from proposal agent."""
    test_name: Optional[str] = Field(description="name of the test")
    test_description: Optional[str] = Field(description="test description")
    null_hypothesis: Optional[str] = Field(description="null hypothesis")
    alternate_hypothesis: Optional[str] = Field(description="alternate hypothesis")

# 3. Docstrings in Google style
def compute_e_value(p_values: List[float], alpha: float) -> float:
    """Compute E-value for sequential testing.

    Args:
        p_values: List of p-values from individual tests
        alpha: Significance level

    Returns:
        Aggregated E-value test statistic

    Raises:
        ValueError: If p_values contains 0 or NaN
    """
    pass
```

### Import Organization

```python
# 1. Standard library (alphabetical)
import io
import json
import logging
import os
import sys

# 2. Third-party (alphabetical)
import numpy as np
import pandas as pd
from langchain_core.prompts import ChatPromptTemplate
from langgraph.graph import StateGraph

# 3. Local imports (relative)
from .utils import get_llm, pretty_print
from .prompt_utils import CODING_AGENT_PROMPT
```

### File Organization

**Typical module structure:**

```python
# 1. Imports
# 2. Constants
MAX_RETRIES = 3
DEFAULT_ALPHA = 0.1

# 3. Type definitions
class GraphState(TypedDict):
    ...

# 4. Pydantic models
class CodeOutput(BaseModel):
    ...

# 5. Helper functions
def parse_output(solution: Dict) -> Any:
    ...

# 6. Main classes
class SequentialFalsificationTest:
    ...

# 7. Main execution (if script)
if __name__ == "__main__":
    ...
```

### Naming Conventions

```python
# Classes: PascalCase
class SequentialFalsificationTest:
    pass

# Functions/methods: snake_case
def falsification_test_coding_agent(state: GraphState) -> GraphState:
    pass

# Constants: UPPER_SNAKE_CASE
MAX_NUM_OF_TESTS = 10

# Private methods: _leading_underscore
def _parse_p_value(output: str) -> float:
    pass

# Type aliases: PascalCase
TestResult = Dict[str, Union[float, str, bool]]
```

### Error Handling

```python
# 1. Use specific exceptions
class TimeoutException(Exception):
    """Raised when code execution exceeds time limit."""
    pass

# 2. Informative error messages
if p_val == 0 or np.isnan(p_val):
    raise ValueError(
        f"Invalid p-value: {p_val}. "
        f"P-values must be in (0, 1). "
        f"Check test implementation."
    )

# 3. Graceful degradation
try:
    result = execute_code(code, timeout=120)
except TimeoutException:
    logging.warning("Code execution timed out, retrying with simpler test")
    result = execute_fallback_test()
```

### Logging

```python
import logging

# Configure at module level
logging.getLogger("httpx").setLevel(logging.WARNING)

# Use in functions
logger = logging.getLogger(__name__)

def validate_hypothesis(hypothesis: str) -> Dict:
    logger.info(f"Starting validation for: {hypothesis}")
    try:
        result = run_tests(hypothesis)
        logger.info(f"Validation complete: {result['decision']}")
        return result
    except Exception as e:
        logger.error(f"Validation failed: {e}", exc_info=True)
        raise
```

---

## Testing Guidelines

### Current State

⚠️ **No formal test suite exists yet.** This is a critical gap that needs to be addressed.

### Recommended Testing Structure

```
tests/
├── __init__.py
├── conftest.py              # pytest configuration and fixtures
├── unit/                    # Unit tests
│   ├── test_utils.py        # Test data loaders
│   ├── test_agent.py        # Test agent functions
│   ├── test_statistics.py   # Test statistical methods
│   └── test_llm_integration.py
├── integration/             # Integration tests
│   ├── test_end_to_end.py   # Full validation workflow
│   └── test_benchmarks.py   # Benchmark loading
└── fixtures/                # Test data
    ├── mock_responses.json  # Mock LLM responses
    └── sample_data.csv      # Sample datasets
```

### Writing Tests

**Unit test example:**

```python
# tests/unit/test_utils.py
import pytest
from unittest.mock import Mock, patch
from popper.utils import ExperimentalDataLoader

@pytest.fixture
def mock_data_path(tmp_path):
    """Create temporary data directory."""
    data_dir = tmp_path / "data"
    data_dir.mkdir()
    # Create mock CSV file
    csv_file = data_dir / "test_data.csv"
    csv_file.write_text("gene,expression\nVAV1,5.2\n")
    return str(data_dir)

def test_experimental_data_loader(mock_data_path):
    """Test data loader initialization."""
    loader = ExperimentalDataLoader(
        path=mock_data_path,
        gene="VAV1"
    )
    assert loader.gene == "VAV1"
    assert loader.path == mock_data_path

def test_data_loader_missing_gene():
    """Test error handling for missing gene."""
    with pytest.raises(ValueError, match="Gene XYZ not found"):
        loader = ExperimentalDataLoader(path="./data", gene="XYZ")
        loader.load_data()
```

**Integration test example:**

```python
# tests/integration/test_end_to_end.py
import pytest
from unittest.mock import Mock
from popper import Popper

@pytest.fixture
def mock_llm_response():
    """Mock LLM to return deterministic code."""
    return """
import numpy as np
from scipy import stats

# Test code
p_value = 0.03
print(f"P-value: {p_value}")
"""

def test_hypothesis_validation_workflow(mock_llm_response, tmp_path):
    """Test complete validation workflow with mocked LLM."""
    with patch('popper.agent.get_llm') as mock_get_llm:
        # Configure mock
        mock_llm = Mock()
        mock_llm.invoke.return_value.content = mock_llm_response
        mock_get_llm.return_value = mock_llm

        # Run validation
        agent = Popper(llm="mock-model")
        agent.register_data(data_path=str(tmp_path), loader_type='custom')
        agent.configure(alpha=0.1, max_num_of_tests=1)

        result = agent.validate(hypothesis="Test hypothesis")

        # Verify
        assert result is not None
        assert 'decision' in result
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=popper --cov-report=html

# Run specific test file
pytest tests/unit/test_utils.py

# Run specific test
pytest tests/unit/test_utils.py::test_experimental_data_loader

# Run with verbose output
pytest -v

# Run with print statements
pytest -s
```

### Test Coverage Goals

- **Unit tests:** >80% coverage of `utils.py`, `agent.py`, `popper.py`
- **Integration tests:** Key workflows (data loading → validation → results)
- **Benchmark tests:** Regression tests for statistical properties

---

## Common Tasks

### Task 1: Add Support for a New LLM Provider

**Location:** `popper/utils.py:get_llm()`

**Steps:**

1. **Identify provider type:**
   - Native LangChain support? Use official integration
   - OpenAI-compatible API? Use `CustomChatOpenAI`
   - Custom protocol? Extend base class

2. **Add to `get_llm()` function:**
   ```python
   def get_llm(
       llm: str,
       is_locally_served: bool = False,
       server_port: int = 8000,
       api_key: str = "EMPTY"
   ):
       # ... existing code ...

       # Add new provider
       if llm.startswith("new-provider/"):
           from langchain_new_provider import ChatNewProvider
           return ChatNewProvider(
               model=llm,
               api_key=os.getenv("NEW_PROVIDER_API_KEY")
           )
   ```

3. **Test with simple validation:**
   ```python
   from popper import Popper
   agent = Popper(llm="new-provider/model-name")
   # Test basic functionality
   ```

4. **Update documentation:**
   - Add example to README.md
   - Update CLAUDE.md

### Task 2: Add a New Statistical Aggregation Method

**Location:** `popper/agent.py:SequentialFalsificationTest`

**Steps:**

1. **Implement statistical method:**
   ```python
   def new_aggregation_method(self, p_values: List[float]) -> float:
       """Compute test statistic using new method.

       Args:
           p_values: List of p-values from individual tests

       Returns:
           Test statistic (reject if < alpha)
       """
       # Implement method
       statistic = your_computation(p_values)
       return statistic
   ```

2. **Add to configuration:**
   ```python
   # In popper/popper.py:configure()
   def configure(self, aggregate_test: Literal['E-value', 'Fisher', 'LLR', 'NewMethod'] = 'E-value'):
       ...
   ```

3. **Update workflow:**
   ```python
   # In agent.py:SequentialFalsificationTest.run()
   if self.aggregate_test == 'NewMethod':
       final_statistic = self.new_aggregation_method(p_values)
   ```

4. **Validate mathematically:**
   - Verify Type-I error control
   - Test on synthetic data with known null
   - Compare power with other methods

### Task 3: Add a New Benchmark Dataset

**Location:** `popper/benchmark.py`

**Steps:**

1. **Create benchmark class:**
   ```python
   class NewBenchmarkHypothesis:
       """Load hypotheses from new benchmark."""

       def __init__(self, num_samples: int, path: str):
           self.num_samples = num_samples
           self.path = path
           self.data = self._load_data()

       def _load_data(self) -> pd.DataFrame:
           """Load benchmark data."""
           # Implementation
           pass

       def get_example(self, idx: int) -> Dict[str, Any]:
           """Get example at index."""
           return {
               'prompt': self.data.iloc[idx]['hypothesis'],
               'answer': self.data.iloc[idx]['ground_truth'],
               'metadata': {...}
           }
   ```

2. **Add to `utils.py` if custom loader needed:**
   ```python
   class NewBenchmarkDataLoader(DataLoader):
       """Data loader for new benchmark."""

       def load_data(self) -> pd.DataFrame:
           # Implementation
           pass
   ```

3. **Create benchmark script:**
   ```python
   # benchmark_scripts/run_new_benchmark.py
   import argparse
   from popper.benchmark import NewBenchmarkHypothesis

   # Implementation similar to run_discovery_bench.py
   ```

4. **Document usage:**
   - Add example to README.md
   - Create example notebook

### Task 4: Improve Error Handling

**Location:** Throughout codebase, especially `popper/agent.py`

**Steps:**

1. **Identify error-prone areas:**
   - LLM API calls
   - Code execution
   - File I/O
   - Statistical computations

2. **Add specific exception handling:**
   ```python
   # Before (generic)
   try:
       result = llm.invoke(prompt)
   except Exception as e:
       print(f"Error: {e}")

   # After (specific)
   from openai import APIError, RateLimitError

   try:
       result = llm.invoke(prompt)
   except RateLimitError:
       logging.warning("Rate limit hit, waiting 60s...")
       time.sleep(60)
       result = llm.invoke(prompt)  # Retry
   except APIError as e:
       logging.error(f"API error: {e}")
       raise RuntimeError(f"LLM call failed: {e}") from e
   ```

3. **Add user-friendly error messages:**
   ```python
   if not os.path.exists(data_path):
       raise FileNotFoundError(
           f"Data path not found: {data_path}\n"
           f"Please run with a valid data directory or use:\n"
           f"  agent.register_data(data_path='./data', loader_type='bio')\n"
           f"to auto-download datasets."
       )
   ```

4. **Add validation at API boundaries:**
   ```python
   # In popper.py:configure()
   def configure(self, alpha: float = 0.1, max_num_of_tests: int = 5):
       if not 0 < alpha < 1:
           raise ValueError(f"alpha must be in (0, 1), got {alpha}")
       if max_num_of_tests < 1:
           raise ValueError(f"max_num_of_tests must be >= 1, got {max_num_of_tests}")
   ```

### Task 5: Add Logging and Debugging Support

**Location:** Throughout codebase

**Steps:**

1. **Add structured logging:**
   ```python
   import logging

   # At module level
   logger = logging.getLogger(__name__)

   # In functions
   def validate_hypothesis(hypothesis: str):
       logger.info(
           "Starting validation",
           extra={
               'hypothesis': hypothesis,
               'alpha': self.alpha,
               'max_tests': self.max_num_of_tests
           }
       )

       for i, test_result in enumerate(self.run_tests()):
           logger.debug(
               f"Test {i+1} complete",
               extra={'p_value': test_result['p_val']}
           )
   ```

2. **Add debug mode:**
   ```python
   # In popper/popper.py
   def configure(self, debug: bool = False):
       """Configure agent.

       Args:
           debug: If True, enable verbose logging and save intermediate results
       """
       self.debug = debug
       if debug:
           logging.basicConfig(level=logging.DEBUG)
           logger.debug("Debug mode enabled")
   ```

3. **Save intermediate results in debug mode:**
   ```python
   if self.debug:
       # Save generated code
       with open(f'debug_test_{i}_code.py', 'w') as f:
           f.write(generated_code)

       # Save LLM responses
       with open(f'debug_test_{i}_response.json', 'w') as f:
           json.dump(llm_response, f, indent=2)
   ```

4. **Add performance profiling:**
   ```python
   import time

   def validate_hypothesis(hypothesis: str):
       start_time = time.time()

       # ... validation logic ...

       elapsed = time.time() - start_time
       logger.info(f"Validation completed in {elapsed:.2f}s")

       if self.debug:
           self._print_performance_stats(elapsed)
   ```

---

## Troubleshooting

### Common Issues

#### Issue 1: "No module named 'popper'"

**Symptom:**
```python
ImportError: No module named 'popper'
```

**Cause:** Package not installed or not in PYTHONPATH

**Solution:**
```bash
# Option 1: Install in development mode
cd POPPER
pip install -e .

# Option 2: Add to PYTHONPATH
export PYTHONPATH="${PYTHONPATH}:/path/to/POPPER"

# Verify
python -c "import popper; print(popper.__version__)"
```

#### Issue 2: Data Not Found

**Symptom:**
```
FileNotFoundError: Data path not found: ./data
```

**Cause:** Data not downloaded or wrong path

**Solution:**
```python
# Let POPPER auto-download
from popper import Popper
agent = Popper(llm="claude-3-5-sonnet-20240620")

# Specify absolute path
import os
data_path = os.path.abspath('./data')
agent.register_data(data_path=data_path, loader_type='bio')

# For custom data, ensure files exist
!ls -la /path/to/your/data  # Should show .csv or .pkl files
```

#### Issue 3: LLM API Errors

**Symptom:**
```
openai.error.RateLimitError: Rate limit exceeded
```

**Cause:** Too many API calls or insufficient quota

**Solution:**
```python
# 1. Use cheaper model for development
agent = Popper(llm="claude-3-5-haiku-20241022")  # Cheaper than Sonnet

# 2. Reduce number of tests
agent.configure(max_num_of_tests=2)  # Instead of default 5

# 3. Add retry logic (upcoming feature)
# 4. Check API key and billing
```

#### Issue 4: Code Execution Timeout

**Symptom:**
```
TimeoutException: Execution surpassed time limit.
```

**Cause:** Generated code takes too long to run

**Solution:**
```python
# Increase timeout (default is 2 minutes)
agent.configure(time_limit=5)  # 5 minutes

# Or simplify hypothesis to reduce computational complexity
```

#### Issue 5: Invalid P-values

**Symptom:**
```
ValueError: Invalid p-value: 0.0. P-values must be in (0, 1).
```

**Cause:** Generated code produces edge case p-values

**Solution:**
- This is a safeguard against numerical errors
- LLM will retry with different test design
- If persistent, check hypothesis clarity
- In debug mode, inspect generated code:
  ```python
  agent.configure(debug=True)
  result = agent.validate(hypothesis)
  # Check debug_test_*_code.py files
  ```

### Debugging Strategies

#### Strategy 1: Enable Verbose Logging

```python
import logging

# Set to DEBUG level
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# Run validation
agent.validate(hypothesis)
```

#### Strategy 2: Inspect LangGraph State

```python
# Access internal state (for development)
from popper.agent import SequentialFalsificationTest

sft = SequentialFalsificationTest(
    hypothesis="Your hypothesis",
    # ... other params ...
)

# Run with state inspection
for i, state in enumerate(sft.run()):
    print(f"Step {i}: {state}")
    print(f"  Error: {state.get('error')}")
    print(f"  P-value: {state.get('p_val')}")
    print(f"  Generation: {state.get('generation')[:100]}...")
```

#### Strategy 3: Mock LLM for Testing

```python
from unittest.mock import Mock

# Create mock LLM
mock_llm = Mock()
mock_llm.invoke.return_value.content = """
import numpy as np
p_value = 0.05
print(f"P-value: {p_value}")
"""

# Inject into agent (requires code modification)
# This is useful for testing without API calls
```

#### Strategy 4: Use Simple Test Cases

```python
# Start with trivial hypothesis
simple_hypothesis = "The mean of [1, 2, 3] is greater than 0"

agent = Popper(llm="claude-3-5-haiku-20241022")
agent.register_data(data_path='./data', loader_type='custom')
agent.configure(alpha=0.1, max_num_of_tests=1)

result = agent.validate(simple_hypothesis)
# Should complete quickly and succeed
```

---

## Important Gotchas

### Gotcha 1: Code Execution is Real

⚠️ **The generated code executes on your system.**

- Do NOT run untrusted hypotheses
- Use Docker for isolation (see `Dockerfile`)
- Multiprocessing provides some isolation but is not sandboxed
- Code can read/write files, make network calls, etc.

**Safe practice:**
```bash
# Run in Docker container
docker build -t popper .
docker run -it --rm \
  -v $(pwd)/data:/app/data \
  -e OPENAI_API_KEY=$OPENAI_API_KEY \
  popper python your_script.py
```

### Gotcha 2: LLM Costs Can Add Up

💰 **Each validation can make 10-50+ LLM calls:**

- Proposal agent: 1 call per test
- Executor agent: 1-5 calls per test (with retries)
- Summarizer: 1 call
- Total: 5-25 calls for 5 tests

**Cost estimation (approximate):**
- GPT-4o: $0.50-$2.00 per validation
- Claude 3.5 Sonnet: $0.30-$1.50 per validation
- Claude 3.5 Haiku: $0.05-$0.20 per validation

**Use Haiku for development:**
```python
agent = Popper(llm="claude-3-5-haiku-20241022")
```

### Gotcha 3: Data Auto-Download

📦 **First run downloads datasets:**

- Biology datasets: ~500MB from Harvard Dataverse
- Downloads to specified `data_path`
- Can take 5-10 minutes
- Cached for subsequent runs

**Pre-download:**
```python
# Download once
agent = Popper(llm="claude-3-5-haiku-20241022")
agent.register_data(data_path='/data', loader_type='bio')
# Wait for download...

# Future runs use cached data
```

### Gotcha 4: Statistical Methods Have Different Properties

📊 **Choose aggregation method carefully:**

| Method | Pros | Cons | Use When |
|--------|------|------|----------|
| **E-value** | Anytime-valid, optimal power | Complex interpretation | Default choice |
| **Fisher's** | Simple, well-known | Requires fixed sample size | Fixed # tests known upfront |
| **Likelihood** | Bayesian interpretation | Requires LLM for likelihood estimation (slow, expensive) | Rich prior knowledge |

**Default to E-value:**
```python
agent.configure(aggregate_test='E-value')  # Recommended
```

### Gotcha 5: Hypothesis Phrasing Matters

📝 **LLM sensitivity to hypothesis wording:**

**Good:**
```python
hypothesis = "Gene VAV1 regulates the production of Interleukin-2 (IL-2)"
# Clear, testable, specific
```

**Bad:**
```python
hypothesis = "VAV1 is important"
# Vague, hard to falsify

hypothesis = "All genes regulate all cytokines"
# Too broad, unfalsifiable

hypothesis = "VAV1 has no effect"
# Null hypothesis (harder for falsification framework)
```

**Best practices:**
- State positive claims (not null hypotheses)
- Be specific about what's being tested
- Include measurable outcomes
- Avoid universal quantifiers ("all", "never")

### Gotcha 6: Reproducibility Challenges

🎲 **LLM non-determinism affects reproducibility:**

- Different runs may generate different tests
- P-values will vary
- Final decisions can differ

**For reproducibility:**
1. Set temperature=0 (deterministic mode)
2. Use seed if supported by LLM
3. Save all intermediate results
4. Report full test designs, not just decisions

**Not yet implemented** (see UPDATES.md for roadmap):
```python
# Future feature
agent.configure(temperature=0, seed=42)
```

### Gotcha 7: Multi-Domain Data Handling

🗂️ **Different loaders for different data types:**

```python
# Biology data (pre-defined datasets)
agent.register_data(data_path='./data', loader_type='bio')
# Looks for specific gene expression files

# DiscoveryBench (hypothesis-specific data)
agent.register_data(data_path='./data', loader_type='discovery_bench')
# Each hypothesis has its own data_loader

# Custom data (your CSV/pickle files)
agent.register_data(data_path='./data', loader_type='custom')
# Loads ALL .csv and .pkl files in directory

# Don't mix types - use separate instances
```

### Gotcha 8: Version Compatibility

🔧 **Dependency version pinning:**

`requirements.txt` pins specific versions:
```
openai==1.61.0
pydantic==2.9.2
scipy==1.13.1
numpy==1.26.4
```

**Issues can arise if you:**
- Update dependencies without testing
- Use different Python versions
- Install conflicting packages

**Safe upgrade process:**
```bash
# 1. Create new environment
conda create -n popper_test python=3.10
conda activate popper_test

# 2. Install and test
pip install -r requirements.txt
python -m pytest  # When tests exist

# 3. If upgrading dependency
pip install --upgrade package_name
# Test thoroughly before committing
```

---

## Resources

### Documentation

- **README.md**: User-facing documentation
- **UPDATES.md**: Repository status and roadmap
- **This file (CLAUDE.md)**: Developer and AI assistant guide
- **demo.ipynb**: Interactive examples
- **Paper**: https://arxiv.org/abs/2502.09858

### Code References

**Key files to understand:**

1. **`popper/agent.py`** - Core logic, start here
   - Lines 52-70: `GraphState` definition
   - Lines 200-300: Coding agent implementation
   - Lines 500-600: Statistical aggregation
   - Lines 800-900: LangGraph workflow

2. **`popper/popper.py`** - User API, check for usage patterns
   - Lines 20-50: Initialization
   - Lines 100-150: Configuration
   - Lines 200-250: Validation entry point

3. **`popper/utils.py`** - Data handling, extend for new data types
   - Lines 50-100: `get_llm()` - LLM instantiation
   - Lines 150-250: `ExperimentalDataLoader`
   - Lines 300-350: `CustomDataLoader`

4. **`popper/prompt_utils.py`** - All prompts, modify for behavior changes
   - Lines 10-50: Coding agent prompts
   - Lines 100-150: Proposal agent prompts
   - Lines 200-250: Summarizer prompts

### External Resources

**LangChain/LangGraph:**
- LangChain Docs: https://python.langchain.com/
- LangGraph Docs: https://langchain-ai.github.io/langgraph/
- Graph State Management: https://langchain-ai.github.io/langgraph/concepts/#state

**Statistical Methods:**
- E-values: Grünwald et al. (2020) - "Safe Testing"
- Fisher's Method: Fisher (1932) - "Statistical Methods for Research Workers"
- Sequential Testing: Johari et al. (2022) - "Always Valid Inference"

**LLM Providers:**
- OpenAI: https://platform.openai.com/docs
- Anthropic: https://docs.anthropic.com/
- vLLM: https://docs.vllm.ai/
- SGLang: https://github.com/sgl-project/sglang

### Contact

**For issues:** https://github.com/snap-stanford/POPPER/issues
**For questions:** Kexin Huang (kexinh@cs.stanford.edu)

---

## Version History

### v1.0.0 (2025-11-17)
- Initial CLAUDE.md creation
- Comprehensive codebase documentation
- Development workflow guidelines
- Testing guidelines and examples
- Common task walkthroughs
- Troubleshooting guide

---

## Contributing to This Guide

This guide should be updated when:
- Major architectural changes occur
- New features are added
- New conventions are established
- Common issues are discovered
- Best practices evolve

**How to update:**
1. Edit this file directly
2. Ensure examples are tested
3. Keep structure consistent
4. Update version history
5. Commit with descriptive message

**Example commit:**
```bash
git add CLAUDE.md
git commit -m "docs: update CLAUDE.md with async execution patterns"
```

---

**Remember:** This guide serves both human developers and AI assistants. Keep it comprehensive, accurate, and up-to-date. When in doubt, over-explain rather than under-explain.

**Happy coding! 🚀**
