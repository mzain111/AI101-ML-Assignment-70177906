\# C2 - Abstractive News Summarisation



\*\*Student:\*\* Muhammad Zain  

\*\*Roll Number:\*\* 70177906  

\*\*Section:\*\* A



\## Project Overview



This project explores abstractive news summarisation using the XSum dataset. It compares a Lead-1 baseline, a BiLSTM encoder-decoder with additive attention, and a fine-tuned T5-small model.



\## Dataset



\- Dataset: EdinburghNLP/XSum

\- Training samples: 20,000

\- Validation samples: 1,000

\- Test samples: 1,000



\## Models



1\. Lead-1 Baseline

2\. BiLSTM Encoder-Decoder with Additive Attention

3\. Fine-tuned T5-small (2 epochs)



\## Test Results



| Model | ROUGE-1 | ROUGE-2 | ROUGE-L |

|---|---:|---:|---:|

| Lead-1 | 16.84 | 1.64 | 12.27 |

| BiLSTM + Attention | 22.27 | 4.68 | 18.59 |

| T5-small | 30.62 | 9.10 | 23.14 |



T5-small achieved the best overall ROUGE scores.



\## Notebook



`70177906\_C2\_Abstractive\_Summarisation.ipynb`



\## Limitations



The LSTM model produces some repetitive and incoherent summaries. T5-small performs better but can still generate factual inaccuracies or hallucinations. Generated summaries require qualitative inspection.



