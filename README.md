# Noir Hello World Tutorial 🌟

Welcome to your first Noir project! This repository contains a simple "Hello World" example to help you get started with Noir, a domain-specific language for writing zero-knowledge circuits.

## What is Noir? 🤔

Noir is a domain-specific language (DSL) for creating zero-knowledge proofs. It allows developers to write circuits in a syntax similar to Rust, making zero-knowledge cryptography more accessible. Noir abstracts away the complexity of constraint systems while providing a familiar programming experience.

### Key Features:
- **Rust-like syntax** - Easy to learn for developers familiar with Rust
- **Zero-knowledge proofs** - Generate proofs without revealing sensitive information  
- **Circuit compilation** - Compiles to arithmetic circuits for proof generation
- **Verification** - Built-in tools for proof verification

## Prerequisites 📋

Before getting started, make sure you have the following installed:

### 1. Nargo (Noir's build tool and package manager)

### 2. Barretenberg (bb) - The proving backend

**Refer to the Noir docs for installing Nargo and Barretenberg. [Click Here!]("https://noir-lang.org/docs/getting_started/quick_start")**

### 3. Verify Installation

Check that everything is installed correctly:
```bash
nargo --version
bb --version
```

## Project Structure 📁

This hello world project has the following structure:

```java
hello_world/
├── Nargo.toml          # Project configuration
├── src/
│   └── main.nr         # Main Noir source file
├── target/             # Build artifacts (generated)
├── Prover.toml        # Prover inputs
└── README.md          # This file
```

### Key Files:

- **`Nargo.toml`** - Contains project metadata and dependencies
- **`src/main.nr`** - The main Noir circuit code
- **`Prover.toml`** - Input values for the circuit
- **`target/`** - Generated build artifacts and proofs

## Understanding the Code 💡

Let's examine the main circuit in `src/main.nr`:

```rust
fn main(x: Field, y: pub Field) {
    assert(x != y);
}
```

This simple circuit:
- Takes two inputs: `x` (private) and `y` (public)
- Asserts that `x` is not equal to `y`
- If the assertion passes, the proof will verify successfully

**Key Concepts:**
- `Field` - Noir's primary data type for circuit elements
- `pub` - Marks `y` as a public input (visible in the proof)
- `x` - Private input (hidden from verifiers)
- `assert` - Creates a constraint in the circuit

## Step-by-Step Tutorial 🚀

Before running this Step-by-step tutorial delete all files and folders except `src/main.nr` and `Nargo.toml`

Follow these steps to build, execute, and verify your first Noir proof:

### Step 1: Check Your Circuit ✅

Verify that your Noir code compiles without errors:

```bash
nargo check
```

**Expected Output:**
```
// No output means success!
```

This command:
- Parses your Noir code
- Checks for syntax errors
- Validates the circuit logic
- Does not generate any artifacts
- Resolve and check dependencies
- Creates `Prover.toml`


### Step 2: Compiling and Executing the Circuit 🔧

Before generating a witness initialize input values x and y in `Prover.toml`
```java
x = "1"
y = "2"
```

Generate a witness for your circuit:

```bash
nargo execute
```

**Expected Output:**
```
[hello_world] Circuit witness successfully solved
[hello_world] Witness saved to target/hello_world.gz
```

This command:
- Runs your circuit with the provided inputs
- Generates a witness (solution) to the circuit
- Saves the witness to `target/hello_world.gz`
- Also creates `target/hello_world.json`, this JSON file contains the compiled ACIR, which includes the circuit's bytecode and its Application Binary Interface (ABI)

**What's a witness?** A witness is a solution to your circuit that satisfies all constraints.

**Note on nargo compile:**
While Noir offers a nargo compile command, you do not need to run it separately if your goal is to use nargo execute. The compilation step is inherently part of nargo execute. However, nargo compile can be used independently if you only require the ACIR without needing to execute the circuit or generate a proof at that moment.

### Step 3: Generate a Proof 🔐

Create a zero-knowledge proof using the Barretenberg backend:

```bash
bb prove -b ./target/hello_world.json -w ./target/hello_world.gz -o ./target
```

**Expected Output:**
```
Scheme is: ultra_honk, num threads: 12
Public inputs saved to "./target/public_inputs"
Proof saved to "./target/proof"
```

This command:
- `-b` - Uses the circuit file (bytecode)
- `-w` - Uses the witness file
- `-o` - Specifies output directory

### Step 4: Generate Verification Key 🔑

Create a verification key for your circuit:

```bash
bb write_vk -b ./target/hello_world.json -o ./target
```

**Expected Output:**
```
Scheme is: ultra_honk, num threads: 12
VK saved to "./target/vk"
```

**What's a verification key?** A verification key contains the information needed to verify proofs for this specific circuit.

### Step 5: Verify the Proof ✨

Verify that your proof is valid:

```bash
bb verify -k ./target/vk -p ./target/proof -i ./target/public_inputs
```

**Expected Output:**
```
Scheme is: ultra_honk, num threads: 12
Proof verified successfully
```

This command:
- `-k` - Uses the verification key
- `-p` - Uses the generated proof
- `-i` - Uses the public inputs

## Understanding the Workflow 🔄

The Noir development workflow follows these stages:

1. **Write** - Create your circuit in Noir
2. **Check** - Validate syntax and logic
3. **Execute** - Generate a witness with inputs
4. **Prove** - Create a zero-knowledge proof
5. **Verify** - Confirm the proof is valid

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Write    │ -> │    Check    │ -> │   Execute   │
│   Circuit   │    │   Circuit   │    │   Circuit   │
└─────────────┘    └─────────────┘    └─────────────┘
                                            │
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Verify    │ <- │  Generate   │ <- │  Generate   │
│    Proof    │    │     VK      │    │    Proof    │
└─────────────┘    └─────────────┘    └─────────────┘
```

## Customizing Inputs 📝

To provide custom inputs to your circuit, create or modify `Prover.toml`:

```toml
x = "1"
y = "2"
```

The circuit will use these values when you run `nargo execute`.

## Next Steps 🚀

Now that you've successfully created your first Noir proof, consider:

1. **Modify the circuit** - Try different constraints and logic
2. **Add more inputs** - Experiment with complex data types
3. **Learn advanced features** - Explore structs, arrays, and functions
4. **Build real applications** - Create circuits for authentication, private voting, etc.

## Resources 📚

- **Official Noir Documentation**: https://noir-lang.org/
- **Noir GitHub Repository**: https://github.com/noir-lang/noir
- **Cyfrin Updraft Noir Course**: https://updraft.cyfrin.io/
- **Community Discord**: Join the Noir community for help and discussions

## Contributing 🤝

Found an issue or want to improve this tutorial? Feel free to:
- Open an issue
- Submit a pull request
- Share feedback

## License 📄

This project is licensed under the MIT License.

---

**Happy proving! 🎉**

*Remember: Zero-knowledge proofs allow you to prove you know something without revealing what that something is. Welcome to the future of privacy-preserving computation!*