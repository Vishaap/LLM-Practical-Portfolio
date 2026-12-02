# Lab 3 – Developing a Tiny Transformer Language Model

**Platform:** Google Colab (CPU)
**Programming language and framework:** Python and PyTorch

## Objective

Thi practical encourages design and training of a small character-level Transformer language model using the "TinyStories" dataset and examine the models’ ability to predict a following character, along with exploring the impact of different model settings.

## Implementation

I imported and examined a section of the TinyStories dataset prior to data preparation. A character-level tokenizer was applied meaning each unique character was allocated a numeric identifier. Sequences of input and target outputs were then constructed so that the model could be trained to predict a subsequent character.

Model was designed using PyTorch while including tokens and position embeddings. Multi-head self-attention with a causal mask and feed forward components formed the model. The transformer encoder layers also apply a residual connection and normalisation. Training used cross-entropy and AdamW optimiser. Training and validation losses were analysed and further assessment was carried out using perplexity. Prompts were used to generate text and different model settings and temperatures were analysed. Validation, and also the causal mask and output alignment, were assessed as well. Finally, the model was saved and reloaded.

Whilst the optional Gradio visualisation tool is embedded in the notebook it was not deployed for this instance.

## Results

The primary model successfully trained on a CPU for 15 epochs and attained a validation loss of **1.5753**. This equates to a model perplexity of **4.83**. By contrast, a model that always guessed a random character from the 75 character vocabulary has a much greater perplexity of 75. Thus it has been demonstrated that the model was capable of identifying valuable character relationships within the chosen stories.

It was also identified that both model size and learning rate influence performance. Out of the different configurations, a 4-layer model produced the best validation loss. However, this took nearly double the time to train compared to the base 2-layer model. Furthermore, the 4-headed model failed to outperform the base. Of the learning rates tested, 0.01 produced the best validation result (**1.5615**) after 5 epochs. Crucially, my primary investigation (learning rate = 0.001) was undertrained. After 5 epochs, the validation loss for this was **2.05** compared to **1.5615** obtained by 0.01. Interestingly, the 5-epoch 0.01 learning rate model performed marginally better than the 15-epoch primary model. For this small model, therefore, a higher learning rate was more successful. Full analysis and examples of text can be seen within the notebook rather than re-presenting the experimentation table below.

![Loss curve](results/loss_curve.png)

Within the notebook a 'results/' directory is created and includes:

- [Story-length distribution](results/story_length_distribution.png)
- [Training and validation loss curve](results/loss_curve.png)
- [Epoch-level loss history](results/loss_history.csv)
- [Model-setting comparison](results/configuration_experiments.csv)
- [Generated text samples](results/generated_samples.txt)
- [Saved model checkpoint](results/tiny_transformer.pt)

Full code, along with logging, experimental analysis and reloading of a chrckpoint, can be viewed in [the Lab 3 notebook](notebooks/Lab_03_Tiny_Transformer.ipynb).

## Observations and challenges

Whilst the model recognised frequent character relationships, the output stories were not fully sensible. There were many instances of partial or incorrectly spelt words. Moreover, raising the temperature to 1.5 greatly reduced the text quality. Therefore, I discovered that a low loss value does not always equate to good story production.

Investigation of the causal mask revealed that, with the mask in place, modifying later characters did not influence prior model predictions. When there was no mask in force, however, prior logit values were altered by **4.19**. Although I anticipated that the unmasked model would have a lower training loss, after just 1 epoch it in fact had a greater loss (2.893) than the masked model (**2.904**). Thus although the probe confirmed that prior model predictions could indeed be influenced by later characters, in this limited investigation it was not evident that the model had taken advantage of this during its training.

I also investigated a wrongly configured model whereby the model was prompted to predict a character that was already present in the input. Despite being badly configured, this model attained a low loss value of **0.18**. Evaluation however, on the appropriate next character prediction task resulted in a score of **6.73**. This investigation emphasised the significance of ensuring that model inputs and outputs are correctly aligned.

## Conclusion

I learnt that it is vital to ensure that a model is assessed on the right output in order to appropriately interpret its loss. Although my incorrectly configured model received a favourable score of **0.18** for the wrong task, its score (**6.73**) for the required next character prediction was poor. Further, I discovered that the primary model (learning rate = 0.001) was undertrained relative to the 0.01 learning rate investigation. Even after 15 epochs, the generated text remained largely incoherent. Fortunately, there is a checkpoint available for continued development. Additional training and refinement would, however, be required to further enhance story generation.

## Learning Outcomes

I learnt how to analyse and understand a model’s loss value. Initially, the **0.18** loss value that my misaligned model received appeared highly favourable. However, when assessed on the correct next character prediction task, the model obtained a much less impressive score of **6.73**. I also learnt how to investigate causal masking by analysing the impact on preceding model logits of modifying subsequent characters. In addition, I recognised that validation outcomes should be analysed to compare different learning rates rather than simply assuming that extra training time will yield better results.

## References

TinyStories: [roneneldan/TinyStories on Hugging Face](https://huggingface.co/datasets/roneneldan/TinyStories)

PyTorch: [TransformerEncoder](https://pytorch.org/docs/stable/generated/torch.nn.TransformerEncoder.html), [TransformerEncoderLayer](https://pytorch.org/docs/stable/generated/torch.nn.TransformerEncoderLayer.html)