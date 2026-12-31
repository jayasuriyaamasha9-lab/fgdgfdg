# python - attendance checker- project
{
  "nbformat": 4,
  "nbformat_minor": 0,
  "metadata": {
    "colab": {
      "provenance": [],
      "authorship_tag": "ABX9TyOADa5F8viGkH3kzSRKqe8A",
      "include_colab_link": true
    },
    "kernelspec": {
      "name": "python3",
      "display_name": "Python 3"
    },
    "language_info": {
      "name": "python"
    }
  },
  "cells": [
    {
      "cell_type": "markdown",
      "metadata": {
        "id": "view-in-github",
        "colab_type": "text"
      },
      "source": [
        "<a href=\"https://colab.research.google.com/github/jayasuriyaamasha9-lab/fgdgfdg/blob/main/SIF2600055_ipynb.ipynb\" target=\"_parent\"><img src=\"https://colab.research.google.com/assets/colab-badge.svg\" alt=\"Open In Colab\"/></a>"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "id": "axEWHkkBHc9q"
      },
      "outputs": [],
      "source": []
    },
    {
      "cell_type": "code",
      "source": [
        "print(\"=== ATTENDANCE CHECKER ===\")\n",
        "\n",
        "\n",
        "name = input(\"Enter student name: \")\n",
        "\n",
        "\n",
        "total_classes = int(input(\"Enter total classes held: \"))\n",
        "attended_classes = int(input(\"Enter classes attended: \"))\n",
        "\n",
        "\n",
        "percentage = (attended_classes / total_classes) * 100\n",
        "\n",
        "print(\"Student Details:\")\n",
        "\n",
        "print(\"Attendance Percentage:\", percentage, \"%\")\n",
        "\n",
        "if percentage >= 75:\n",
        "    print(\"Allowed for exam\")\n",
        "else:\n",
        "    print(\"Not allowed for exam\")"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "TXqZ5LqeAZ86",
        "outputId": "2688d81a-927b-4ff7-dce5-0117b0735904"
      },
      "execution_count": null,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "=== ATTENDANCE CHECKER ===\n",
            "Enter student name: amasha\n",
            "Enter total classes held: 25\n",
            "Enter classes attended: 19\n",
            "Student Details:\n",
            "Attendance Percentage: 76.0 %\n",
            "Allowed for exam\n"
          ]
        }
      ]
    }
  ]
}
