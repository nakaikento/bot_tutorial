FROM jupyter/datascience-notebook:latest

USER root

# 必要なライブラリのインストールとパッケージリストのクリーンアップ
RUN apt-get update \
  && apt-get install -y \
    fonts-ipaexfont \
  && rm -rf /var/lib/apt/lists/*

# requirements.txt をコピーしてPythonライブラリをインストール
# Dockerfileが /docker_images/jupyter にあるため、親ディレクトリのファイルをコピー
COPY requirements.txt /tmp/
RUN pip install --no-cache-dir -r /tmp/requirements.txt

# matplotlibで日本語を使えるようにする
# RUN sed -i '/font\.family/d' /opt/conda/lib/python*/site-packages/matplotlib/mpl-data/matplotlibrc
# RUN echo "font.family: IPAexGothic" >> /opt/conda/lib/python*/site-packages/matplotlib/mpl-data/matplotlibrc
RUN find /opt/conda/lib/ -name "matplotlibrc" -exec sed -i '/font\.family/d' {} \;
RUN find /opt/conda/lib/ -name "matplotlibrc" -exec echo "font.family: IPAexGothic" >> {} \;
RUN rm -rf /home/jovyan/.cache

USER jovyan