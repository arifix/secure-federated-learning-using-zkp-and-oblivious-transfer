# Secure Federated Learning Using Zero-Knowledge Proofs and Oblivious Transfer

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-ee4c2c?logo=pytorch)
![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle)
![Status](https://img.shields.io/badge/Project-Academic-success)

## Assignment Information

| Information    | Details                                                                                              |
| -------------- | ---------------------------------------------------------------------------------------------------- |
| Title          | **Zero-Knowledge Proofs & Oblivious Transfer in Federated Learning**                                 |
| Course Title   | **Special Study in Information and Communication Technology (Federated AI Security for Healthcare)** |
| Course Code    | **ICT 6700**                                                                                         |
| Course Teacher | **Dr. M A Moyeen - Assistant Professor, IICT, KUET**                                                 |

## Student Information

| Information | Details                                                  |
| ----------- | -------------------------------------------------------- |
| Name        | **Md. Arif Khan**                                        |
| Roll No     | **2671560**                                              |
| Semester    | **July-2026**                                            |
| Program     | **M.Sc. Eng. in ICT**                                    |
| University  | **Khulna University of Engineering & Technology (KUET)** |

---

## Project Overview

This project extends [Assignment 2](https://github.com/arifix/ecg-arrhythmia-classification-using-federated-learning), where 10 simulated hospitals train an ECG heartbeat classifier with FedAvg. Plain FedAvg has two problems:

- The server cannot know if an update is valid. One bad client can destroy the global model.
- If the server looks at every update to check it, the client loses privacy.

Two protocols are added to solve this:

- **Zero-Knowledge Proof (ZKP):** each client proves that the norm of its update is below a limit, without showing the update.
- **Oblivious Transfer (OT):** each client downloads one of 5 class-specific model heads. The server does not learn which one, and the client does not learn the other four.

Three methods are compared, with honest clients and with 2 malicious clients: **Plain FedAvg**, **FedAvg + ZKP** and **FedAvg + ZKP + OT**.

---

## Dataset and Model

Dataset, preprocessing and model are the same as Assignment 2.

- **MIT-BIH Arrhythmia Database**, CSV version: **[View Dataset on Kaggle](https://www.kaggle.com/datasets/mondejar/mitbih-database)**
- 109,448 beats, 5 AAMI classes (N, S, V, F, Q), 260 samples per beat
- 21,890 beats for testing, 2,000 beats kept by the server, the rest divided equally across 10 clients (IID)
- 1D-CNN with 46,405 parameters
- 20 rounds, 5 clients per round, 2 local epochs

---

## Protocol Design

### One Round

1. The client downloads the global model, and one class head by OT.
2. The client trains locally and calculates its update.
3. The client sends a commitment of the update and the norm proof. The server verifies it and rejects bad ones.
4. Accepted clients upload the update with pairwise masks.
5. The masks cancel in the sum. The server checks the sum against the commitments and updates the global model.

### ZKP Module

All protocols use the G1 group of the BLS12-381 curve. The curve arithmetic is from the `py-arkworks-bls12381` library, and the protocols are written in the notebook.

The update is changed to integers `x` and committed with a Pedersen commitment `C = r*H + x_1*G_1 + ... + x_d*G_d`. The client proves that it knows `x` inside `C` and `||x||² <= B²`.

| Part           | What it proves                                                | How                                                                              |
| -------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Opening        | Client knows `x`                                              | Schnorr / Sigma protocol for a vector, answer is `z = m + c*x`                   |
| Norm           | Committed value `S` is equal to `<x,x>`                       | `<z,z> = <m,m> + 2c<m,x> + c²<x,x>` is checked on commitments                     |
| Range          | `B² - S` is not negative                                      | Bit commitments, with an OR-proof that each bit is 0 or 1                        |
| No wrap-around | No weight is so large that its square becomes small modulo Q  | 128 random 0/1 sums of the weights are shown with a mask, and they must be small |

The challenge is made with Fiat-Shamir. The hash also includes the round, client id, sample count, bound and global model hash, so a proof cannot be used again in another round or by another client.

The bound is B = 5.19. It is 10% above the largest honest norm in a one-round pilot.

### OT Module

1-out-of-5 OT with the Chou-Orlandi protocol:

1. Server sends `A = a*P`
2. Client with choice `c` sends `B = b*P + c*A`
3. Server encrypts each item `i` with key `Hash(a*(B - i*A))` and sends all 5
4. Client can calculate only the key of item `c`, which is `Hash(b*A)`

**What is selected:** after every round the server fine-tunes 5 versions of the last layer on its own 2,000 beats, each with more weight on one class. The client selects the class where its local recall is the lowest. This choice says something about the patients of the hospital, so it should stay private.

Secure aggregation is also needed for this. If the server could see a single update, it could guess which head the client started from.

---

## Security Assumptions

- Discrete log and CDH problems are hard in BLS12-381 G1, and the hash function works like a random oracle.
- **Clients can be malicious** in the update they send. The ZKP covers this.
- **The server is honest-but-curious.** It follows the protocol but tries to learn from what it sees.
- The server does not work together with clients. If it colludes with all other accepted clients in a round, it can remove the masks.
- If only one client is accepted in a round, the sum is the update of that client. A real system should require a minimum number.
- Clients report their real sample count, and no client drops out in the middle of a round.

---

## Results

### Phase A: ZKP Tests

Each case was repeated 10 times. "Over the bound" cases were tested with updates 1% over and 5 times over.

| Case                                               | Accepted | Rejected | Failed Check |
| -------------------------------------------------- | -------: | -------: | ------------ |
| Honest update                                      |       10 |        0 | -            |
| Update just below the bound                        |       10 |        0 | -            |
| Over the bound, fake norm                          |        0 |       20 | norm         |
| Over the bound, negative range                     |        0 |       20 | range        |
| Over the bound, proof of another update            |        0 |       20 | opening      |
| Over the bound, wrap-around                        |        0 |       20 | wrap-around  |
| Old proof in a new round                           |        0 |       10 | opening      |
| Proof of another client                            |        0 |       10 | opening      |
| One response changed                               |        0 |       10 | opening      |

The wrap-around forgery is accepted if its check is removed, so this part is necessary.

### Phase B: OT Tests

| Test                                                        | Result    |
| ----------------------------------------------------------- | --------- |
| Chosen item opened                                          | 500 / 500 |
| Other items opened with the receiver's key                  | 0 / 2000  |
| Choice guessed from the server's view (random guess is 20%) | 20.5%     |

The guessing test is only a sanity check. The real reason for receiver privacy is that `B` is a uniform random point for every choice.

### Phase C: Classification (%)

| Model                              | Accuracy | Precision (Macro) | Recall (Macro) | F1 (Macro) | F1 (Weighted) | F1 Macro, Last 5 Rounds |
| ---------------------------------- | -------: | ----------------: | -------------: | ---------: | ------------: | ----------------------: |
| Plain FedAvg                       |    98.87 |             95.55 |          90.08 |      92.58 |         98.83 |                   92.25 |
| FedAvg + ZKP                       |    98.85 |             95.45 |          90.41 |      92.72 |         98.82 |                   92.21 |
| FedAvg + ZKP + OT                  |    98.81 |             95.23 |          90.15 |      92.45 |         98.78 |                   92.34 |
| Plain FedAvg (attack)              |    85.83 |             41.18 |          40.13 |      35.90 |         83.31 |                   48.22 |
| FedAvg + ZKP (attack)              |    98.82 |             95.18 |          89.55 |      92.11 |         98.78 |                   91.87 |
| FedAvg + ZKP + OT (attack)         |    98.83 |             95.66 |          90.11 |      92.61 |         98.80 |                   91.97 |
| FedAvg + ZKP (within-bound attack) |    98.09 |             94.53 |          82.51 |      87.15 |         97.98 |                   88.01 |

Weighted precision and recall are in `results/model_comparison.csv`.

![Convergence curves](results/convergence_curves.png)

### Invalid Update Rejection

| Run                                | Honest Updates | Honest Rejected | Malicious Updates | Malicious Rejected | Rejection Rate |
| ---------------------------------- | -------------: | --------------: | ----------------: | -----------------: | -------------: |
| FedAvg + ZKP (attack)              |             78 |               0 |                22 |                 22 |           100% |
| FedAvg + ZKP + OT (attack)         |             78 |               0 |                22 |                 22 |           100% |
| FedAvg + ZKP (within-bound attack) |             78 |               0 |                22 |                  0 |             0% |

### Overhead

| Model             | Proof (s/client) | Verify (s/client) | Secure Aggregation (s/round) | OT (ms/client) | OT (KB/client) | Communication (MB/client/round) |
| ----------------- | ---------------: | ----------------: | ---------------------------: | -------------: | -------------: | ------------------------------: |
| Plain FedAvg      |                0 |                 0 |                            0 |              0 |              0 |                            0.35 |
| FedAvg + ZKP      |             1.33 |              0.92 |                         0.41 |              0 |              0 |                            1.96 |
| FedAvg + ZKP + OT |             1.73 |              1.20 |                         0.56 |           2.99 |           6.60 |                            1.97 |

The proof is the same in both ZKP rows. The time difference is only from the load of the machine.

![Crypto cost](results/crypto_cost.png)

### Discussion

- **Security does not reduce accuracy.** Without attack, all three methods are within 0.3 points of macro F1.
- **ZKP protects from large poisoned updates.** With 2 malicious clients, plain FedAvg falls to 35.90% macro F1. With ZKP it stays at 92.11%, and no honest client was rejected.
- **ZKP does not stop every attack.** It limits the size of an update, not its direction. When the malicious clients stayed inside the bound, all 22 updates were accepted. Macro F1 was 87.15%, and recall of class F was 47.50% compared to 73.12% without attack.
- **The bound is loose in later rounds.** Honest norms are about 4.8 in round 1 but only about 2.3 later, and the bound stays 5.19. A bound that gets smaller over time would leave less space for the attacker.
- **OT costs very little, and it is for privacy, not accuracy.** The class heads helped in the first rounds (macro F1 64.13% vs 54.05% after round 1), but there is no real difference at the end. This early gain is from the extra server data, not from OT.
- **The proof is large.** It is 1.43 MB for a 0.18 MB model, because the Sigma protocol sends one response for every weight. Bulletproofs would make it much smaller, but slower to create.

---

## Project Structure

```text
secure-federated-learning-using-zkp-and-oblivious-transfer/
│
├── secure-federated-learning-using-zkp-and-oblivious-transfer.ipynb
├── README.md
├── dataset/
│   └── mitbih_database/        (download from Kaggle)
└── results/
    ├── zkp_tests.csv
    ├── zkp_cost.csv
    ├── zkp_log.csv
    ├── ot_tests.csv
    ├── ot_cost.csv
    ├── model_comparison.csv
    ├── model_comparison.png
    ├── per_class_recall.csv
    ├── rejection_rate.csv
    ├── overhead.csv
    ├── round_history.csv
    ├── convergence_curves.png
    ├── crypto_cost.png
    └── confusion_matrix_attack.png
```

---

## How to Run

### Kaggle

1. Create a new Kaggle Notebook and import the `.ipynb` file.
2. Add the [MIT-BIH Database](https://www.kaggle.com/datasets/mondejar/mitbih-database) as input.
3. Turn on **Internet** in the notebook settings. It is needed to install the curve library.
4. Run all cells.

### Local Jupyter Notebook

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn torch sympy py-arkworks-bls12381 jupyter
jupyter notebook
```

Download the dataset and put the CSV and annotation files inside `dataset/mitbih_database/`. The full notebook took about 50 minutes on a 2-core CPU. For a quick test, set `ROUNDS = 2`.

The training uses a fixed seed. The cryptographic values are random in every run, but they do not change the accuracy.

---

## Limitations

- This is a prototype for learning. The protocol code is not audited and is not protected from timing attacks.
- The norm proof does not detect small poisoned updates, label flipping or backdoors.
- If a client proves one update and uploads another, the server detects it and skips the round, but it does not know which client did it.
- A malicious server could send broken items in OT and learn from who complains. The server is assumed to follow the protocol.
- The final model can still leak some information about training data. Differential privacy is not used.
- Only IID clients and one random seed were used. The train/test split is by beat, not by patient, same as Assignment 2.

---

## References

- Schnorr, *Efficient Signature Generation by Smart Cards*, Journal of Cryptology, 1991
- Pedersen, *Non-Interactive and Information-Theoretic Secure Verifiable Secret Sharing*, CRYPTO 1991
- Cramer, Damgård, Schoenmakers, *Proofs of Partial Knowledge and Simplified Design of Witness Hiding Protocols*, CRYPTO 1994 (OR-proof)
- Chou, Orlandi, *The Simplest Protocol for Oblivious Transfer*, LATINCRYPT 2015
- Bonawitz et al., *Practical Secure Aggregation for Privacy-Preserving Machine Learning*, CCS 2017
- McMahan et al., *Communication-Efficient Learning of Deep Networks from Decentralized Data*, AISTATS 2017 (FedAvg)
- Moody, Mark, *The Impact of the MIT-BIH Arrhythmia Database*, IEEE Eng in Med and Biol, 2001

---

## Disclaimer

This project is for academic purposes only. It is not a medical device and must not be used for diagnosis.
