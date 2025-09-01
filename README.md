# Install & load packages
packages <- c("ggplot2", "dplyr")
lapply(packages, function(p) if (!require(p, character.only = TRUE)) install.packages(p))

library(ggplot2)
library(dplyr)

# ---- Simulate patient temperatures ----
set.seed(999)
n <- 80
patients <- data.frame(
  PatientID = 1:n,
  Temperature = rnorm(n, mean = 37, sd = 0.8)  # average ~37°C
)

# ---- Fever detection ----
fever_threshold <- 38
patients <- patients %>%
  mutate(Status = ifelse(Temperature >= fever_threshold, "Fever", "Normal"))

# ---- Summary ----
print(table(patients$Status))

# ---- Plot distribution ----
ggplot(patients, aes(x = Temperature, fill = Status)) +
  geom_histogram(binwidth = 0.3, color = "black", alpha = 0.7, position = "identity") +
  geom_vline(xintercept = fever_threshold, color = "red", linetype = "dashed", size = 1) +
  scale_fill_manual(values = c("Normal" = "skyblue", "Fever" = "tomato")) +
  labs(title = "Patient Temperature Distribution with Fever Detection",
       x = "Temperature (°C)",
       y = "Number of Patients") +
  theme_minimal()
# sim...
just testing
