# Password Generator

Cryptographically secure password generator with customizable rules.

## Installation

```bash
npm install -g @jy02140251/password-generator
```

## CLI Usage

```bash
# Generate password (default 16 chars)
pwgen

# Custom length
pwgen --length 32

# No symbols
pwgen --no-symbols

# Only alphanumeric
pwgen --alphanumeric

# Generate multiple
pwgen --count 5
```

## Programmatic API

```typescript
import { generatePassword, calculateEntropy } from 'password-generator';

const password = generatePassword({
  length: 20,
  uppercase: true,
  lowercase: true,
  numbers: true,
  symbols: true,
  excludeSimilar: true, // Exclude 0, O, l, 1
  excludeAmbiguous: true, // Exclude {}[]()
});

const entropy = calculateEntropy(password);
console.log(`Password: ${password}`);
console.log(`Entropy: ${entropy} bits`);
```

## Features

- Cryptographically secure (uses `crypto.randomBytes`)
- Configurable character sets
- Entropy calculation
- Password strength meter
- Pronounceable password option
- Passphrase generation

## License

MIT