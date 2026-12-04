FROM python
RUN pip install debugpy
RUN useradd pydbg -u 1000
USER pydbg

# ENTRYPOINT ["debugpy", "--listen", "0.0.0.0:5678", "--wait-for-client"]